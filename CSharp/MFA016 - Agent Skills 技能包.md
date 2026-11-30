# MFA016 - Agent Skills 技能包

在上一篇關於 Microsoft Agent Framework 系列教學文章 "MFA015 - Responses API 代理" 中，我們學會了使用Microsoft Agent Framework（MAF）建立 Responses API 代理，並理解它與 Chat Completions API 在多輪對話管理、推論能力及 Token 使用量上的差異。最大的收穫： Responses API 的優勢在於簡化多輪對話管理，並支援推論摘要等進階能力，但減少傳輸訊息不代表一定節省 Token。開發 AI Agent 時，應根據對話狀態管理需求、推論能力與實際 Token 成本，選擇合適的 API。

![](../Images/mvp9980.png)

在完成這篇文章的練習之後，

接下來看看如何做到這樣的效果。

# 建立 Console 專案
* 開啟 Visual Studio 2026
* 選擇「建立新專案」
* 在 [建立新的專案] 視窗中，在右方清單內，找到並選擇「主控台應用程式」 項目
* 然後點擊右下方「下一步」按鈕
* 此時將會看到 [設定新的專案] 對話窗
* 在該對話窗的 [專案名稱] 欄位中，輸入專案名稱，例如 "csAgentSkillsAgent"
* 然後點擊右下方「下一步」按鈕
* 接著會看到 [其他資訊] 對話窗
* 在這個對話窗內，確認使用底下的選項
    * 架構：.NET 10.0 (或更新版本)
    * 勾選 不要使用最上層陳述式 (這是我的個人習慣)
* 然後點擊右下方「建立」按鈕
* 現在，已經完成了這個 Console 主控台 專案的建立

## 安裝需要用到的 NuGet 套件

要完成這個第一次接觸 Microsoft Agent Framework 練習專案，需要安裝以下幾個 NuGet 套件：

### Microsoft.Agents.AI.OpenAI

這個套件是微軟官方為 .NET 整合 AI 服務所提供的擴充套件，專門用於與 OpenAI 進行整合。它實現了 IChatClient 與 IEmbeddingGenerator 核心抽象介面，讓開發人員能以一致的程式碼，輕鬆串接 OpenAI 或相容的 API 端點（例如 Azure OpenAI、GitHub Models 等）。

* 滑鼠右擊 [csAgentSkillsAgent] 專案節點
* 點選彈出功能表的 [管理 NuGet 套件] 項
* 在 [瀏覽] 索引標籤中，搜尋並且安裝底下的 NuGet 套件
    * Microsoft.Extensions.AI

# 宣告 API 端點與 Key 環境變數

關於這個小節的內容，將會在這個系列每篇文章中都會用到，因此，可以參考 [MFA001 Microsoft Agent Framework 初次體驗開發出 AI 代理](https://csharpkh.blogspot.com/2026/10/mfa001-microsoft-agent-framework-ai.html) 文章中的 [宣告 API 端點與 Key 環境變數] 說明內容，若這裡提到的環境變數已經建立好了，則可以跳過這個小節內容。

# 修改 Program.cs 程式碼

為了要完成這個需求 : 如何用 Azure OpenAI 的 gpt-5.6-luna 聊天模型建立一個簡單 AI 代理，並產生一篇與鵝有關的詩。
因此，我們需要修改 Program.cs 程式碼，這時需要完成底下的操作。

* 在專案內，找到並且開啟 [Program.cs] 檔案
* 使用底下程式碼內容來取代 [Program.cs] 檔案的內容

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using System.ClientModel;
using System.ComponentModel;
using System.Globalization;
using System.Text;
using System.Text.Json;
using System.Text.RegularExpressions;
using ChatMessage = Microsoft.Extensions.AI.ChatMessage; // OpenAI.Chat 也有 ChatMessage，這裡指定用 MEAI 的

namespace csAgentSkillsAgent;

internal class Program
{
    // 所有代理共用的基本指示；技能包代理的「技能摘要」會由 AgentSkillsProvider 自動附加在後面
    private const string BaseInstructions = "你是工程團隊的助理，請用繁體中文回答。";

    // 問題 A：跟週報無關。技能包代理應該「只看到摘要、不載入技能」
    private const string QuestionA = "用一句話說明什麼是站立會議（stand-up meeting）？";

    // 問題 B：寫週報。技能包代理應該 load_skill → read_skill_resource（→ run_skill_script）
    private const string QuestionB =
        """
        幫我把這些本週工作筆記整理成週報，姓名：王小明。
        - 修好登入頁在 Safari 白畫面的 bug（已上線）
        - 訂單 API 加了快取，平均回應從 820ms 降到 310ms
        - 報表匯出功能做到一半，大概七成，下週三前應該可以弄完
        - 和 PM 對了會員分級規格，還有兩個欄位沒定案，要等行銷部回覆
        - 測試環境資料庫空間快滿了（剩 8%），需要 DevOps 幫忙擴充
        - 下週要開始做推播通知的技術評估
        - 本週 Jira 排了 8 張單，完成 5 張
        """;

    // 由觀察用中介層累加：目前這一題的統計
    private static QuestionStat? current;

    static async Task Main(string[] args)
    {
        Console.OutputEncoding = Encoding.UTF8;

        var apiKey = Environment.GetEnvironmentVariable("AzureOpenAI_Key");
        var endpoint = Environment.GetEnvironmentVariable("AzureOpenAI_Endpoint");
        var model = "gpt-5.6-luna";

        if (string.IsNullOrWhiteSpace(apiKey) || string.IsNullOrWhiteSpace(endpoint))
        {
            Console.WriteLine("請先設定環境變數 AzureOpenAI_Key 與 AzureOpenAI_Endpoint 後再執行。");
            return;
        }

        IChatClient chatClient =
            new ChatClient(
                    model,
                    new ApiKeyCredential(apiKey),
                    new OpenAIClientOptions { Endpoint = new Uri(endpoint) })
                .AsIChatClient()
                // 觀察用中介層：掛在 ChatClientAgent 內建的函式呼叫迴圈「下面」，所以每一次往返 LLM 都看得到
                .AsBuilder().Use(Observe, null).Build();

        var skillsFolder = Path.Combine(AppContext.BaseDirectory, "skills");
        Console.WriteLine($"使用的模型：{model}");
        Console.WriteLine($"File 來源的技能資料夾：{skillsFolder}");

        var stats = new List<QuestionStat>();

        // ── 示範一：File 來源 —— 指定資料夾，AgentSkillsProvider 自己找 */SKILL.md，並把同資料夾的 .md 等檔案當成資源
        Header("示範一：File 來源（skills/weekly-report/SKILL.md ＋ 範本檔）");
        using (var fileProvider = new AgentSkillsProvider(skillsFolder, options: TrustedSkillOptions()))
        {
            stats.AddRange(await RunBothQuestionsAsync("File", CreateAgent(chatClient, "週報助理（File）", fileProvider)));
        }

        // ── 示範二：Inline 來源 —— 在程式碼裡 new AgentInlineSkill，再用 AddResource／AddScript 掛上資源與腳本
        Header("示範二：Inline 來源（AgentInlineSkill，程式碼內建）");
        var inlineSkill = new AgentInlineSkill(
            name: WeeklyReportContent.SkillName,
            description: WeeklyReportContent.Description,
            instructions: WeeklyReportContent.CodeInstructions("Inline"));
        inlineSkill.AddResource("template", WeeklyReportContent.Template, "週報範本（Markdown），必須照這份範本的標題與順序輸出");
        inlineSkill.AddResource("writing-guide", WeeklyReportContent.WritingGuide, "週報用語規範");
        inlineSkill.AddResource("this-week", () => WeeklyReportContent.ThisWeek(), "本週一到週五的日期範圍"); // 委派 = 動態資源
        inlineSkill.AddScript("completion-rate", (int done, int total) => WeeklyReportContent.CompletionRate(done, total),
            "依完成項數與總項數計算本週完成率，並回傳燈號");

        using (var inlineProvider = new AgentSkillsProvider([inlineSkill], TrustedSkillOptions()))
        {
            stats.AddRange(await RunBothQuestionsAsync("Inline", CreateAgent(chatClient, "週報助理（Inline）", inlineProvider)));
        }

        // ── 示範三：Class 來源 —— WeeklyReportSkill : AgentClassSkill<WeeklyReportSkill>，資源與腳本用屬性標註
        Header("示範三：Class 來源（AgentClassSkill ＋ [AgentSkillResource]／[AgentSkillScript]）");
        using (var classProvider = new AgentSkillsProvider([new WeeklyReportSkill()], TrustedSkillOptions()))
        {
            stats.AddRange(await RunBothQuestionsAsync("Class", CreateAgent(chatClient, "週報助理（Class）", classProvider)));
        }

        // ── 對照組：不用技能包，把 SKILL.md、範本、用語規範「全部」塞進 instructions
        Header("對照組：不用技能包，完整技能內容全部塞進 instructions");
        var fullInstructions = string.Join(Environment.NewLine + Environment.NewLine,
            BaseInstructions,
            "以下是寫週報的完整規範，使用者要求寫週報時請遵守：",
            File.ReadAllText(Path.Combine(skillsFolder, "weekly-report", "SKILL.md")),
            File.ReadAllText(Path.Combine(skillsFolder, "weekly-report", "assets", "weekly-report-template.md")),
            File.ReadAllText(Path.Combine(skillsFolder, "weekly-report", "references", "writing-guide.md")));
        AIAgent baselineAgent = new ChatClientAgent(chatClient, new ChatClientAgentOptions
        {
            Name = "週報助理（全塞 instructions）",
            ChatOptions = new ChatOptions { Instructions = fullInstructions }
        });
        stats.AddRange(await RunBothQuestionsAsync("全塞 instructions", baselineAgent));

        PrintSummary(stats);
    }

    // 本範例的技能都是自己寫的、可信任的，所以關掉三個技能工具的核准；
    // 預設三個工具都「需要核准」，若不關掉，代理會停在 ToolApprovalRequestContent 等人回覆（參考 MFA011）。
    // 另一種做法是保留核准，再用 UseToolApproval() 搭配 AgentSkillsProvider.ReadOnlyToolsAutoApprovalRule 自動放行唯讀工具。
    private static AgentSkillsProviderOptions TrustedSkillOptions() => new()
    {
        DisableLoadSkillApproval = true,
        DisableReadSkillResourceApproval = true,
        DisableRunSkillScriptApproval = true,
    };

    // 技能包就是一個 AIContextProvider：跟 MFA013 的 CompactionProvider 一樣掛在 AIContextProviders
    private static AIAgent CreateAgent(IChatClient chatClient, string name, AgentSkillsProvider skills) =>
        new ChatClientAgent(chatClient, new ChatClientAgentOptions
        {
            Name = name,
            ChatOptions = new ChatOptions { Instructions = BaseInstructions },
            AIContextProviders = [skills]
        });

    private static async Task<List<QuestionStat>> RunBothQuestionsAsync(string agentLabel, AIAgent agent)
    {
        var result = new List<QuestionStat>();

        foreach (var (key, question) in new[] { ("A", QuestionA), ("B", QuestionB) })
        {
            Section($"{agentLabel}｜問題 {key}：{FirstLine(question)}");

            current = new QuestionStat(agentLabel, key);
            AgentResponse response = await agent.RunAsync(question); // 每題獨立，不共用 session，token 數字才乾淨
            result.Add(current);

            Console.WriteLine("  [代理回答]");
            Console.WriteLine(Indent(response.Text, "    "));
            Console.WriteLine($"  小計：呼叫 LLM {current.LlmCalls} 次｜技能工具：{ToolList(current)}｜" +
                              $"輸入 token {current.InputTokens}／輸出 token {current.OutputTokens}");
        }

        return result;
    }

    // ── 觀察用中介層：印出每一次往返 LLM 時「代理到底看到了什麼、要求了什麼」
    private static async Task<ChatResponse> Observe(
        IEnumerable<ChatMessage> messages, ChatOptions? options, IChatClient innerClient, CancellationToken cancellationToken)
    {
        var list = messages.ToList();
        var stat = current!;
        stat.LlmCalls++;

        var toolNames = options?.Tools?.Select(t => t.Name).ToList() ?? [];
        Console.WriteLine($"  ▶ 第 {stat.LlmCalls} 次呼叫 LLM：送出 {list.Count} 則訊息｜可用工具：" +
                          (toolNames.Count > 0 ? string.Join("、", toolNames) : "（無）"));

        // 系統提示詞 = ChatOptions.Instructions ＋ 系統訊息；AgentSkillsProvider 會在這裡加上 <available_skills> 摘要
        var systemPrompt = string.Join(Environment.NewLine,
            new[] { options?.Instructions }
                .Concat(list.Where(m => m.Role == ChatRole.System).Select(m => m.Text))
                .Where(text => !string.IsNullOrEmpty(text)));

        if (stat.LlmCalls == 1)
        {
            stat.FirstSystemPromptChars = systemPrompt.Length;
            Console.WriteLine($"    系統提示詞長度：{systemPrompt.Length} 字");

            // 第一題的第一次呼叫印出技能摘要，證明代理平時只看到 name 與 description
            var skillsBlock = Regex.Match(systemPrompt, "<available_skills>.*?</available_skills>", RegexOptions.Singleline);
            if (stat.Question == "A" && skillsBlock.Success)
            {
                Console.WriteLine("    系統提示詞裡的技能摘要（代理平時只看得到這些）：");
                Console.WriteLine(Indent(skillsBlock.Value, "      │ "));
            }
        }

        // 上一輪工具執行完的結果，會在這一次呼叫被帶回給 LLM：印出是哪個工具、多少字
        foreach (var functionResult in list.SelectMany(m => m.Contents).OfType<FunctionResultContent>()
                     .Where(r => stat.SeenResults.Add(r.CallId)))
        {
            var text = ResultText(functionResult.Result);
            stat.CallNames.TryGetValue(functionResult.CallId, out var toolName);
            Console.WriteLine($"    ◀ 帶回工具結果：{toolName ?? functionResult.CallId}（{text.Length} 字）→ {Preview(text)}");

            // load_skill 的回傳就是完整技能內容，尾端會附上 <available_resources>／<available_scripts> 清單
            if (toolName == AgentSkillsProvider.LoadSkillToolName)
            {
                foreach (var line in text.Split('\n').Select(l => l.Trim())
                             .Where(l => l.StartsWith("<available_") || l.StartsWith("<resource") || l.StartsWith("<script")))
                {
                    Console.WriteLine($"      │ {line}");
                }
            }
        }

        ChatResponse response = await innerClient.GetResponseAsync(list, options, cancellationToken);

        stat.InputTokens += response.Usage?.InputTokenCount ?? 0;
        stat.OutputTokens += response.Usage?.OutputTokenCount ?? 0;

        // LLM 這一輪要求呼叫哪些工具（load_skill／read_skill_resource／run_skill_script）
        foreach (var call in response.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>())
        {
            stat.CallNames[call.CallId] = call.Name;
            var arguments = call.Arguments is null ? "" : JsonSerializer.Serialize(call.Arguments, JsonOptions);
            stat.ToolCalls.Add(call.Name);
            Console.WriteLine($"    ✦ LLM 要求呼叫：{call.Name} {arguments}");
        }

        Console.WriteLine($"    token：輸入 {response.Usage?.InputTokenCount}／輸出 {response.Usage?.OutputTokenCount}");
        return response;
    }

    private static readonly JsonSerializerOptions JsonOptions = new()
    {
        Encoder = System.Text.Encodings.Web.JavaScriptEncoder.UnsafeRelaxedJsonEscaping // 中文不要被轉成 \uXXXX
    };

    private static string ResultText(object? result) => result switch
    {
        null => "",
        string s => s,
        JsonElement { ValueKind: JsonValueKind.String } e => e.GetString() ?? "",
        _ => result.ToString() ?? ""
    };

    private static void PrintSummary(List<QuestionStat> stats)
    {
        Header("對照小結");

        Console.WriteLine("  ┌ 問題 A（與週報無關）：技能包代理只帶著摘要，對照組則每次都帶著完整規範");
        foreach (var s in stats.Where(s => s.Question == "A")) PrintSummaryRow(s);

        Console.WriteLine("  ┌ 問題 B（寫週報）：技能包代理需要時才載入完整內容與資源");
        foreach (var s in stats.Where(s => s.Question == "B")) PrintSummaryRow(s);

        var baselineA = stats.FirstOrDefault(s => s.Agent == "全塞 instructions" && s.Question == "A");
        var skillA = stats.Where(s => s.Agent != "全塞 instructions" && s.Question == "A").ToList();
        if (baselineA is not null && skillA.Count > 0)
        {
            var averageSkillA = skillA.Average(s => s.InputTokens);
            Console.WriteLine();
            Console.WriteLine($"  問題 A：技能包代理平均輸入 {averageSkillA:0} token，對照組 {baselineA.InputTokens} token，" +
                              $"每次無關的對話省下約 {baselineA.InputTokens - averageSkillA:0} token。");
        }

        Console.WriteLine();
        Console.WriteLine("  注意：技能包代理本身有固定成本——AgentSkillsProvider 預設的技能說明提示詞，加上 load_skill 等三個工具定義。");
        Console.WriteLine("        兩邊系統提示詞的「字數」差不多，token 卻差很多：預設說明提示詞是英文（約 4 個字元 1 個 token），");
        Console.WriteLine("        而對照組多送的是中文範本與規範（約 1 個字 1 個 token），這些內容技能包代理平常完全不必送。");
        Console.WriteLine();
        Console.WriteLine("  觀察：技能包把「摘要常駐、內容按需載入」——平常每一輪只多付 name＋description 的 token；");
        Console.WriteLine("        真的要寫週報時才多幾次往返去 load_skill／read_skill_resource／run_skill_script。");
        Console.WriteLine("        技能越多、內容越長（範本、規範、參考文件），平常省下的就越多；");
        Console.WriteLine("        反過來說，若每一題都會用到同一個技能，把它直接寫進 instructions 反而比較省往返。");
    }

    private static void PrintSummaryRow(QuestionStat s) =>
        Console.WriteLine($"  │ {s.Agent,-18}｜系統提示詞 {s.FirstSystemPromptChars,5} 字｜呼叫 LLM {s.LlmCalls} 次｜" +
                          $"輸入 token {s.InputTokens,6}｜技能工具：{ToolList(s)}");

    private static string ToolList(QuestionStat stat) =>
        stat.ToolCalls.Count == 0 ? "（無）" : string.Join(" → ", stat.ToolCalls);

    private static string FirstLine(string text) => text.Split('\n')[0].Trim();

    private static string Preview(string text)
    {
        var oneLine = Regex.Replace(text, @"\s+", " ").Trim();
        return oneLine.Length <= 60 ? oneLine : oneLine[..60] + "…";
    }

    private static string Indent(string text, string prefix) =>
        string.Join(Environment.NewLine, text.Split('\n').Select(line => prefix + line.TrimEnd('\r')));

    private static void Header(string title)
    {
        Console.WriteLine();
        Console.WriteLine(new string('=', 70));
        Console.WriteLine($"  {title}");
        Console.WriteLine(new string('=', 70));
    }

    private static void Section(string title)
    {
        Console.WriteLine();
        Console.WriteLine($"【{title}】");
    }
}

/// <summary>一個代理回答一題的統計（由觀察用中介層累加）。</summary>
internal sealed class QuestionStat(string agent, string question)
{
    public string Agent { get; } = agent;
    public string Question { get; } = question;
    public int LlmCalls { get; set; }
    public int FirstSystemPromptChars { get; set; }
    public long InputTokens { get; set; }
    public long OutputTokens { get; set; }
    public List<string> ToolCalls { get; } = [];
    public Dictionary<string, string> CallNames { get; } = [];
    public HashSet<string> SeenResults { get; } = [];
}

/// <summary>
/// Class 來源的「寫週報」技能：繼承 AgentClassSkill&lt;T&gt;（T 填自己，CRTP 寫法），
/// 用屬性標註資源與腳本，框架會用反射自動找出來，列進 load_skill 回傳內容的
/// &lt;available_resources&gt;／&lt;available_scripts&gt; 區塊。
/// </summary>
internal sealed class WeeklyReportSkill : AgentClassSkill<WeeklyReportSkill>
{
    // 摘要（name + description）：這是代理「平時」唯一看得到的部分，會被放進系統提示詞的 <available_skills>
    public override AgentSkillFrontmatter Frontmatter { get; } = new(
        WeeklyReportContent.SkillName,
        WeeklyReportContent.Description);

    // 完整指示：只有模型呼叫 load_skill("weekly-report") 時才會送進上下文
    protected override string Instructions => WeeklyReportContent.CodeInstructions("Class");

    // 靜態資源：用屬性提供
    [AgentSkillResource("template")]
    [Description("週報範本（Markdown），必須照這份範本的標題與順序輸出")]
    public string Template => WeeklyReportContent.Template;

    [AgentSkillResource("writing-guide")]
    [Description("週報用語規範")]
    public string WritingGuide => WeeklyReportContent.WritingGuide;

    // 動態資源：用方法提供，每次 read_skill_resource 都會重新執行，所以日期永遠是「今天所在的這一週」
    [AgentSkillResource("this-week")]
    [Description("本週一到週五的日期範圍")]
    public string ThisWeek() => WeeklyReportContent.ThisWeek();

    // 腳本：模型透過 run_skill_script 呼叫，參數由 AIFunctionFactory 依方法簽章自動產生 JSON schema
    [AgentSkillScript("completion-rate")]
    [Description("依完成項數與總項數計算本週完成率，並回傳燈號")]
    private static string CompletionRate(
        [Description("本週已完成的項數")] int done,
        [Description("本週排定的總項數")] int total) =>
        WeeklyReportContent.CompletionRate(done, total);
}

/// <summary>
/// Inline 與 Class 兩種來源共用的技能內容。內容刻意與 skills/weekly-report 資料夾的 File 版本一致，
/// 三種來源的差別只在「技能是怎麼定義、怎麼交給 AgentSkillsProvider 的」。
/// </summary>
internal static class WeeklyReportContent
{
    public const string SkillName = "weekly-report";

    public const string Description =
        "把零散的本週工作筆記整理成格式一致的工程師週報（本週完成、進行中、風險與需求、下週計畫）。使用者要求寫週報、整理本週進度時使用。";

    public static string CodeInstructions(string sourceKind) => $"""
        # 寫週報（{sourceKind} 來源）

        你現在載入的是「寫週報」技能的完整內容。請依照下列步驟產出週報：

        1. 先用 `read_skill_resource` 讀取 `template`，週報必須完全照這份範本的標題與順序輸出。
        2. 再用 `read_skill_resource` 讀取 `writing-guide`，遵守裡面的用語規範。
        3. 用 `read_skill_resource` 讀取 `this-week` 取得本週日期範圍，填進標題。
        4. 筆記裡有「完成 X 項、共 Y 項」之類的數字時，務必用 `run_skill_script` 呼叫 `completion-rate` 計算完成率與燈號，不要自己心算。
        5. 把使用者的工作筆記逐條歸類到「本週完成／進行中／風險與需求／下週計畫」四個區塊。
        6. 筆記沒提到的內容不要自己編；區塊沒有內容時寫「無」。
        7. 只輸出週報本身，不要加開場白或結語。
        """;

    // 與 skills/weekly-report/assets/weekly-report-template.md 相同（Inline／Class 版多了燈號欄位）
    public const string Template = """
        # 週報｜{姓名}｜{本週日期範圍}

        **本週完成率：** {完成數}/{總數}（{百分比}%）{燈號}

        ## 一、本週完成
        - {項目}：{成果，盡量量化}

        ## 二、進行中
        - {項目}：{目前進度}，預計 {完成時間}

        ## 三、風險與需求
        - {風險或需要的協助}（需要誰：{對象}）

        ## 四、下週計畫
        - {項目}
        """;

    // 與 skills/weekly-report/references/writing-guide.md 相同
    public const string WritingGuide = """
        # 週報用語規範

        - 每一條以動詞開頭，例如「完成」「修正」「導入」「評估」，不要寫成流水帳。
        - 能量化就量化：寫「API 平均回應時間從 820ms 降到 310ms」，不要只寫「效能變好」。
        - 一條只講一件事，每條不超過 40 個字。
        - 進行中的項目一定要附「預計完成時間」。
        - 風險要寫出「影響」與「需要誰協助」，不要只寫「有點卡」。
        - 使用繁體中文與台灣慣用的技術用語（例如「資料庫」「程式碼」「部署」）。
        """;

    /// <summary>動態資源：以今天為準，算出本週一到週五（例如 2026/11/02（一）～2026/11/06（五））。</summary>
    public static string ThisWeek()
    {
        var today = DateTime.Today;
        int offset = ((int)today.DayOfWeek + 6) % 7; // 週一 = 0 … 週日 = 6
        var monday = today.AddDays(-offset);
        var friday = monday.AddDays(4);
        return $"{monday:yyyy/MM/dd}（一）～{friday:yyyy/MM/dd}（五）";
    }

    /// <summary>腳本：計算完成率並給燈號（≥ 80% 綠燈、≥ 50% 黃燈、其餘紅燈）。</summary>
    public static string CompletionRate(int done, int total)
    {
        if (total <= 0) return "總項數必須大於 0";
        if (done < 0 || done > total) return "完成項數必須介於 0 到總項數之間";

        double rate = Math.Round(done * 100.0 / total, MidpointRounding.AwayFromZero);
        string light = rate >= 80 ? "🟢 綠燈" : rate >= 50 ? "🟡 黃燈" : "🔴 紅燈";
        return string.Create(CultureInfo.InvariantCulture, $"完成率 {done}/{total}（{rate:0}%），燈號：{light}");
    }
}
```

這個程式一開始將會讀取 API Key 與服務端點的數據，接著如同前面的範例相同，先建立一個 IChatClient 物件。接者建立 IChatClient 物件，變數名稱為 chatClient 。對於這個物件，將會綁定觀察用中介層 Observe：掛在 chatClient 內建的函式呼叫迴圈「下面」，所以每一次往返 LLM 都看得到完整的呼叫過程。

首先將會看到的是 示範一：File 來源 —— 指定資料夾，AgentSkillsProvider 自己找 */SKILL.md，並把同資料夾的 .md 等檔案當成資源，然後將會載入資料夾中的技能，讓週報助理回答兩個問題，並記錄執行結果，在此建立一個型別為 AgentSkillsProvider 的 fileProvider 物件，其中參數 `options: TrustedSkillOptions()` 用來設定技能選項。這個方法將會回傳一個 AgentSkillsProviderOptions 物件，將 DisableLoadSkillApproval & DisableReadSkillResourceApproval & DisableRunSkillScriptApproval 設為 true。這三個屬性值分別代表了禁止載入技能審核、禁止讀取技能資源審核以及禁止執行技能腳本審核。當有這三個屬性設定之後，這個程式將會表現出不需要額外審核即可載入、讀取與執行技能的行為。那為什麼要這樣做呢? 因為在開發或測試階段，我們希望能快速載入與測試技能，而不需要每次都經過繁瑣的審核流程。而 stats 這個物件將會用來統計週報助理回答問題的結果，這個物件將會是型別為 List<QuestionStat> 的集合物件，QuestionStat 代表每個問題的統計資訊。在這個系統中對於 QuestionStat 類別定義成員將會有：Agent, Question, LlmCalls, FirstSystemPromptChars, InputTokens, OutputTokens, ToolCalls, CallNames, SeenResults，這些成員分別用來記錄代理人名稱、問題內容、LLM 呼叫次數、首次系統提示詞字元數、輸入與輸出 Token 數量、工具呼叫次數、呼叫的工具名稱以及看到的結果。有了這些資訊將會幫助我們分析週報助理的表現，找出可能的瓶頸與改進空間。

接下來是關於 RunBothQuestionsAsync 這個方法將會需要兩個參數，分別為 agentLabel（代理人標籤，用來識別是哪個代理人回答問題）以及 agent（型別為 AIAgent 的代理人物件，用來執行問題的回答）。其中，第二個引數會透過 CreateAgent 方法建立，該方法需要三個參數，分別為 IChatClient chatClient、string agentLabel 以及 AgentSkillsProvider fileProvider。這三個參數分別代表了聊天客戶端、代理人標籤以及技能提供者。當這個代理人物件建立的時候，會指定系統提示詞為 "你是工程團隊的助理，請用繁體中文回答。"，另外，將 AgentSkillsProvider 型別物件，指定給代理人物件的 AIContextProvidrs 屬性，這個屬性用於提供代理人所需的技能上下文。這樣一來，代理人就能夠在回答問題時，根據所提供的技能上下文，靈活地調用相應的技能來完成任務。

當呼叫了 RunBothQuestionsAsync 方法之後，將會建立一個 result 集合物件 List<QuestionStat>，用來存放每個問題的統計資訊。這個 result 物件將會該函式要回傳的內容，也就是最終的統計結果。接著將會有一個迴圈，依序處理每個問題，記錄代理人的回答與統計資訊，並將每個問題的統計結果加入 result 集合中。這裡會有 QuestionA / QuestionB 兩個問題依序被處理。這兩個問題分別為 `用一句話說明什麼是站立會議（stand-up meeting）？` / `幫我把這些本週工作筆記整理成週報，姓名：王小明。- 修好登入頁在 Safari 白畫面的 bug（已上線）- 訂單 API 加了快取，平均回應從 820ms 降到 310ms - 報表匯出功能做到一半，大概七成，下週三前應該可以弄完 - 和 PM 對了會員分級規格，還有兩個欄位沒定案，要等行銷部回覆 - 測試環境資料庫空間快滿了（剩 8%），需要 DevOps 幫忙擴充 - 下週要開始做推播通知的技術評估 - 本週 Jira 排了 8 張單，完成 5 張`。

接下來就是建立一個 QuestionStat 物件，用來記錄每個問題的統計資訊。這個物件會在每次處理問題時被建立，並在代理人回答問題後更新相關的統計數據，最後加入 result 集合中。而後將會呼叫所傳送進來的代理人物件的 RunAsync 方法，讓代理人回答問題，在此將會把 question 傳送過去。在此將每題獨立，不共用 session，token 數字才乾淨。每次處理完問題後，會將統計資訊輸出到控制台，方便即時查看代理人的表現。

對於中介軟體綁定的觀察者， Observe 方法內，會得到一個 toolName 集合物件，這代表目前可用的工具名稱列表， load_skill / read_skill_resource / run_skill_script ，這三個是是 Agent Skills 機制提供的三個標準工具（Tools），分別表示為 載入技能	取得 SKILL.md 的完整操作說明，讀取資源	讀取技能附帶的文件、規範或範本，執行腳本	執行技能所提供的 Python、C# 或其他受支援腳本，如底下觀察到的螢幕截圖。

![](../Images/mvp9979.png)

雖然 MAF 已經將這三個工具提供給 LLM，但不代表 LLM 已經呼叫它們。

接下來將會取得此次的系統提示詞，也就是儲存在 systemPrompt 變數裡的內容。

```plaintext
你是工程團隊的助理，請用繁體中文回答。
You have access to skills containing domain-specific knowledge and capabilities.
Each skill provides specialized instructions, reference documents, and assets for specific tasks.

<available_skills>
  <skill>
    <name>weekly-report</name>
    <description>把零散的本週工作筆記整理成格式一致的工程師週報（本週完成、進行中、風險與需求、下週計畫）。使用者要求寫週報、整理本週進度時使用。</description>
  </skill>
</available_skills>

When a task aligns with a skill's domain, follow these steps in exact order:
- Use `load_skill` to retrieve the skill's instructions.
- Follow the provided guidance.
- Use `read_skill_resource` to read any referenced resources, using the name exactly as listed
   (e.g. `"style-guide"` not `"style-guide.md"`, `"references/FAQ.md"` not `"FAQ.md"`).
- Use `run_skill_script` to run referenced scripts, using the name exactly as listed.
Only load what is needed, when it is needed.
```

從上面的系統提示詞可以看到，代理人會取得可用技能的摘要資訊，這些資訊包含技能的名稱與描述，並且會依照提示詞中的指示，使用 load_skill、read_skill_resource 以及 run_skill_script 這三個工具來完成任務。這樣的設計確保了代理人在回答問題時，能夠根據技能上下文靈活地調用相應的技能。

而在這個專案內， SKILL.md 檔案內容如下

![](../Images/mvp9978.png)

```markdown
---
name: weekly-report
description: 把零散的本週工作筆記整理成格式一致的工程師週報（本週完成、進行中、風險與需求、下週計畫）。使用者要求寫週報、整理本週進度時使用。
license: MIT
---

# 寫週報（File 來源）

你現在載入的是「寫週報」技能的完整內容。請依照下列步驟產出週報：

1. 先用 `read_skill_resource` 讀取 `assets/weekly-report-template.md`，週報必須完全照這份範本的標題與順序輸出。
2. 再用 `read_skill_resource` 讀取 `references/writing-guide.md`，遵守裡面的用語規範。
3. 把使用者的工作筆記逐條歸類到「本週完成／進行中／風險與需求／下週計畫」四個區塊。
4. 筆記裡有「完成 X 項、共 Y 項」之類的數字時，自己計算完成率（四捨五入到整數百分比），填進範本的「本週完成率」欄位。
5. 筆記沒提到的內容不要自己編；區塊沒有內容時寫「無」；不知道日期範圍時，標題的日期寫「本週」。
6. 只輸出週報本身，不要加開場白或結語。
```

關於 weekly-report-template.md 檔案內容如下：

```markdown
# 週報｜{姓名}｜{本週日期範圍}

**本週完成率：** {完成數}/{總數}（{百分比}%）

## 一、本週完成
- {項目}：{成果，盡量量化}

## 二、進行中
- {項目}：{目前進度}，預計 {完成時間}

## 三、風險與需求
- {風險或需要的協助}（需要誰：{對象}）

## 四、下週計畫
- {項目}
```

底下是 writing-guide.md 的內容：

```markdown
# 週報用語規範

- 每一條以動詞開頭，例如「完成」「修正」「導入」「評估」，不要寫成流水帳。
- 能量化就量化：寫「API 平均回應時間從 820ms 降到 310ms」，不要只寫「效能變好」。
- 一條只講一件事，每條不超過 40 個字。
- 進行中的項目一定要附「預計完成時間」。
- 風險要寫出「影響」與「需要誰協助」，不要只寫「有點卡」。
- 使用繁體中文與台灣慣用的技術用語（例如「資料庫」「程式碼」「部署」）。
```

繼續回到 Observe 方法內，若第一次呼叫 LLM (stat.LlmCalls == 1)，會印出系統提示詞的長度以及技能摘要，這樣可以確認代理人在平時只看到技能的名稱與描述，而不會直接看到完整的技能內容。接著會進入到迴圈內，對於 `list.SelectMany(m => m.Contents).OfType<FunctionResultContent>().Where(r => stat.SeenResults.Add(r.CallId))` 這個敘述，會過濾出尚未被觀察過的工具執行結果，並印出是哪個工具執行了多少字的結果。

這段會從 list 裡找出尚未記錄過的工具執行結果：
•	list.SelectMany(m => m.Contents)：取出所有訊息中的內容。
•	.OfType<FunctionResultContent>()：只保留工具呼叫的結果。
•	.Where(r => stat.SeenResults.Add(r.CallId))：只留下 CallId 尚未出現過的結果。HashSet.Add 遇到新 ID 會回傳 true 並記錄它；重複的 ID 則回傳 false。
因此 foreach 只會處理每個工具結果一次，避免重複輸出。









```csharp
    // ── 觀察用中介層：印出每一次往返 LLM 時「代理到底看到了什麼、要求了什麼」
    private static async Task<ChatResponse> Observe(
        IEnumerable<ChatMessage> messages, ChatOptions? options, IChatClient innerClient, CancellationToken cancellationToken)
    {
        var list = messages.ToList();
        var stat = current!;
        stat.LlmCalls++;

        var toolNames = options?.Tools?.Select(t => t.Name).ToList() ?? [];
        Console.WriteLine($"  ▶ 第 {stat.LlmCalls} 次呼叫 LLM：送出 {list.Count} 則訊息｜可用工具：" +
                          (toolNames.Count > 0 ? string.Join("、", toolNames) : "（無）"));

        // 系統提示詞 = ChatOptions.Instructions ＋ 系統訊息；AgentSkillsProvider 會在這裡加上 <available_skills> 摘要
        var systemPrompt = string.Join(Environment.NewLine,
            new[] { options?.Instructions }
                .Concat(list.Where(m => m.Role == ChatRole.System).Select(m => m.Text))
                .Where(text => !string.IsNullOrEmpty(text)));

        if (stat.LlmCalls == 1)
        {
            stat.FirstSystemPromptChars = systemPrompt.Length;
            Console.WriteLine($"    系統提示詞長度：{systemPrompt.Length} 字");

            // 第一題的第一次呼叫印出技能摘要，證明代理平時只看到 name 與 description
            var skillsBlock = Regex.Match(systemPrompt, "<available_skills>.*?</available_skills>", RegexOptions.Singleline);
            if (stat.Question == "A" && skillsBlock.Success)
            {
                Console.WriteLine("    系統提示詞裡的技能摘要（代理平時只看得到這些）：");
                Console.WriteLine(Indent(skillsBlock.Value, "      │ "));
            }
        }

        // 上一輪工具執行完的結果，會在這一次呼叫被帶回給 LLM：印出是哪個工具、多少字
        foreach (var functionResult in list.SelectMany(m => m.Contents).OfType<FunctionResultContent>()
                     .Where(r => stat.SeenResults.Add(r.CallId)))
        {
            var text = ResultText(functionResult.Result);
            stat.CallNames.TryGetValue(functionResult.CallId, out var toolName);
            Console.WriteLine($"    ◀ 帶回工具結果：{toolName ?? functionResult.CallId}（{text.Length} 字）→ {Preview(text)}");

            // load_skill 的回傳就是完整技能內容，尾端會附上 <available_resources>／<available_scripts> 清單
            if (toolName == AgentSkillsProvider.LoadSkillToolName)
            {
                foreach (var line in text.Split('\n').Select(l => l.Trim())
                             .Where(l => l.StartsWith("<available_") || l.StartsWith("<resource") || l.StartsWith("<script")))
                {
                    Console.WriteLine($"      │ {line}");
                }
            }
        }

        ChatResponse response = await innerClient.GetResponseAsync(list, options, cancellationToken);

        stat.InputTokens += response.Usage?.InputTokenCount ?? 0;
        stat.OutputTokens += response.Usage?.OutputTokenCount ?? 0;

        // LLM 這一輪要求呼叫哪些工具（load_skill／read_skill_resource／run_skill_script）
        foreach (var call in response.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>())
        {
            stat.CallNames[call.CallId] = call.Name;
            var arguments = call.Arguments is null ? "" : JsonSerializer.Serialize(call.Arguments, JsonOptions);
            stat.ToolCalls.Add(call.Name);
            Console.WriteLine($"    ✦ LLM 要求呼叫：{call.Name} {arguments}");
        }

        Console.WriteLine($"    token：輸入 {response.Usage?.InputTokenCount}／輸出 {response.Usage?.OutputTokenCount}");
        return response;
    }
```



接著將會是 示範二：Inline 來源 —— 在程式碼裡 new AgentInlineSkill，再用 AddResource／AddScript 掛上資源與腳本





週報助理將會依序回答兩個問題，並將每個問題的統計資訊記錄到 stats 集合中。這些統計資訊包括代理人名稱、問題內容、LLM 呼叫次數、首次系統提示詞字元數、輸入與輸出 Token 數量、工具呼叫次數、呼叫的工具名稱以及看到的結果。透過這些資料，我們可以分析週報助理在回答問題時的表現，找出可能的瓶頸與改進空間。

接著將會建立 AIAgent 物件，變數名稱為 agent ，這裡使用的系統提示詞會告訴模型 "你是冰箱食材助理，請使用繁體中文。只列出照片中看得到的食材，份量用「約 3 顆」「半盒」這類估計文字；包裝看不出內容物時，名稱寫你的最佳判斷，並在備註寫「不確定」，不要硬猜品牌或口味。建議 3 道家常菜，盡量只用照片中的食材；每道菜都要列出用到的現有食材與還需要另外準備的食材。冰箱食材助理"它是一個冰箱助理，負責分析現有食材並提供建議菜色。" ；從這裡提供的系統提示詞可以看出，模型會依照這些規則來分析冰箱中的食材並給出建議菜色。

# 執行結果

現在來看看這個範例程式碼的執行結果。

* 在 Visual Studio 2026 下，按下 F5 鍵執行程式，將會看到程式輸出的結果。

```plaintext

```
