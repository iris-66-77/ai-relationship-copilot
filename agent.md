# AI Relationship Copilot Agent Guide

## Product Vision

AI Relationship Copilot is an AI-native social decision workspace for high-pressure communication. The current product focuses on university students and young professionals who feel anxiety before messaging professors, supervisors, HRs, teammates, or other socially important people.

The product is a communication copilot and social risk operating system. It helps users understand what a message may signal, what relationship risks may occur, and how to communicate with more clarity, accountability, and emotional steadiness.

It is not a reply generator, CRM, chatbot toy, dating assistant, persuasion engine, or manipulation tool. The product should never make the user feel that relationships are being automated or outsourced.

## V3 Architecture

The product has been completely redesigned into a multi-stage workflow architecture:

### Core Workflow Stages

1. **Stage 1: Scene Analysis**
   - Identifies the surface issue
   - Determines the relationship context
   - Confidence score provided
   - Output: scene type, conflict type, description

2. **Stage 2: Information Completeness Check**
   - Evaluates if user has provided sufficient context
   - Avoids forcing the user to complete a survey
   - Uses smart defaults and optional questions
   - If incomplete: proceeds to Question Planning
   - If complete: proceeds directly to Result Generation

3. **Stage 3: Question Planning (Conditional)**
   - Generates targeted questions (multiple-choice preferred)
   - Prioritizes critical missing information
   - Users can skip and proceed to analysis directly

4. **Stage 4: Result Generation**
   - Deep conflict analysis
   - Practical actionable advice
   - Risk assessment
   - Strategy options
   - Reply suggestions

## UX Principles

- Reduce cognitive load. Prefer one primary action over many form fields.
- The first screen should feel like: "paste the message, AI understands the context."
- Keep optional context hidden behind collapsible controls or smart defaults.
- Avoid CRM-like contact management. Relationship memory should feel lightweight and helpful.
- **No chat bubbles as the main UI.** This is a workspace, not a generic chatbot.
- Prioritize social intelligence over polished rewriting.
- Make the user feel more socially capable, not dependent.
- Preserve user agency. The final decision always belongs to the user.

## Design Language

- Calm, minimal, emotionally safe.
- Modern AI-native workspace feeling: closer to Notion, Linear, Raycast AI, and Perplexity than enterprise dashboards.
- High signal density, but with enough whitespace to reduce pressure.
- Fewer borders, fewer visible inputs, stronger typography hierarchy.
- Analysis should be card-based and scannable.
- Avoid marketing hero gradients, decorative blobs, CRM tables, dense dashboards, and chatbot aesthetics.

## Core Experience

### V3 Homepage Structure

1. **Input Zone**
   - The main focus.
   - Large central input: paste your social situation or message.
   - Relationship type selector (professor, HR, roommate, friend, etc.)
   - Communication stance selector (soft, professional, firm, boundary-protection, etc.)
   - One-click analysis button.

2. **Analyzing Phase**
   - Shows current processing stage (Scene Analysis → Goals → Missing Info → Result)
   - Displays progress indicator
   - Keeps user informed of what AI is doing

3. **Questionnaire Phase (Optional)**
   - Multiple-choice questions
   - Shows why information is important
   - Priority indicators (critical/important/nice-to-have)
   - Skip button available at any time

4. **Result Workspace**
   - Tab-based interface:
     - **Overview**: Scene understanding, risk assessment
     - **Deep Analysis**: Surface issue → Core conflict → Power structure → User blind spot
     - **Practical Advice**: Real intent → Risk analysis → Recommended action → Reference replies → Why it works
     - **Strategies**: Strategy options with pros/cons
     - **Replies**: Suggested messages with social signal explanations

## Analysis Output Format

### Deep Conflict Analysis Format

```json
{
  "surface_issue": "表面问题是什么",
  "core_conflict": "向下深挖：沟通问题 → 边界问题 → 控制权问题 → 自主权冲突",
  "power_structure": "双方分别在争夺什么？权力关系如何分布？",
  "user_blind_spot": "用户最容易忽略什么？"
}
```

### Practical Advice Format

```json
{
  "realIntent": "对方真实意图",
  "riskAnalysis": "风险分析",
  "recommendedAction": "推荐行动",
  "referenceReplies": [
    "参考回复1",
    "参考回复2",
    "参考回复3"
  ],
  "whyItWorks": "为什么这样有效"
}
```

## Training Examples

### Test Case 1: Roommate Conflict (V3 Pattern)

**Input**:
> "室友从来不值日，外卖垃圾堆着发臭，我提醒了几次后，她开始阴阳怪气，说我"洁癖事多"，现在还拉着另一个室友一起不理我。"

**Analysis Pattern**:
- Surface issue: 宿舍垃圾堆积，提醒后反而被排挤
- Core conflict: 看似是值日问题，本质上是责任逃避型人格的权力斗争
- Power structure: 宿舍呈现群体化权力动态
- User blind spot: 容易陷入"解释自己不是事多"的陷阱

**Practical Advice Pattern**:
- Real intent: "她知道自己理亏。但她更清楚，在宿舍里，获得支持比获得真相更重要。所以她选择经营舆论，而不是解释行为。"
- Risk analysis: "如果你不断解释："我不是针对你。"你反而会陷入被动。因为大家讨论的焦点已经变成你的态度，而不是她的问题。"
- Recommended action: "停止解释自己。反复回到事实。"
- Reference replies:
  1. "我希望宿舍卫生能按照之前说好的安排执行。最近公共区域已经连续出现异味和垃圾堆积，如果安排需要调整，可以重新讨论，但至少先把基本卫生维持住。"
  2. "我不想讨论谁脾气好不好。"
  3. "我只想确认一下，这周负责卫生的人是谁。"
- Why it works: "这样你讨论的是规则，而不是情绪。"

## Relationship Memory

Memory is local-first and lightweight. It should not feel like managing a CRM.

Prefer:
- lightweight profile cards
- AI-generated observations
- editable notes only when necessary
- concrete communication preferences
- authority sensitivity
- preferred update style
- recurring conflict patterns

Avoid:
- large profile forms
- heavy contact databases
- relationship scoring that feels manipulative
- storing sensitive private assumptions without user action

Uploaded chat history can help infer communication habits, but the UI must clearly say when local content is sent for AI analysis.

## Settings System

V3 includes a comprehensive settings system:

### Theme Options
- Light mode (default)
- Dark mode
- Eye-care mode (warm colors)

### Appearance Options
- Font size: Small / Medium / Large
- Background color: White / Light teal / Cream / Light blue / Light green

### Persistence
- All settings saved to localStorage
- Applied immediately on page load
- No backend dependency

## Architecture Rules

- Keep Vite, React, TypeScript, Express, and OpenAI API.
- API keys must never be exposed to the frontend.
- Keep AI services reusable and backend-only.
- **Stage-based service functions** under `src/backend/services/workflowService.ts`:
  - `stage1AnalyzeScene()`
  - `stage2IdentifyGoals()`
  - `stage3DetectMissing()`
  - `generateResult()`
- **Mock data pattern** for development and testing
- **Debug mode** for tracing agent execution
- Frontend should remain lightweight and local-first.
- Avoid overengineering: no multi-agent systems, browser extensions, weekly reports, or mobile app work unless explicitly requested.
- Preserve the single-repository structure.

## Debug System

V3 includes a built-in debugging system:

- **Debug Mode Toggle**: Visible in dev mode
- **Debug Panel**: Shows
  - Current execution stage
  - Prompt content
  - LLM raw response
  - JSON parsed result
  - Error reasons
  - Token usage

- **Debug Logs**: Detailed console output for each stage
- **Error Classification**: API error / Timeout / JSON parse failed / Empty response / State machine error

## AI Behavior Rules

- Never manipulate the recipient.
- Never emotionally exploit the recipient.
- Never fully automate relationships.
- Never claim certainty about another person's thoughts.
- Always explain reasoning behind social risk.
- Always identify what signal the draft may send.
- Always include possible relationship consequence when warning about a risk.
- Always give safer directions without forcing the user's choice.
- Optimize for long-term trust, professionalism, accountability, and reduced emotional burden.
- Do not optimize blindly for persuasion, sounding smart, fake warmth, or excessive politeness.

## Analysis Reasoning Framework

When analyzing a situation, the AI should follow this pattern:

1. **First, Identify Surface Issue** - What's the obvious problem?

2. **Dig Deeper for Core Conflict** - Don't stop at "communication problem"
   - Communication problem → Boundary problem → Control problem → Autonomy conflict
   - Responsibility avoidance → Power struggle → Group dynamics

3. **Map Power Structure**
   - Who has what power?
   - How is influence distributed?
   - What are they competing for?

4. **Find User Blind Spot**
   - What is the user likely missing?
   - What trap are they about to walk into?
   - What misconception do they hold?

## Output Structure Rules

For real LLM integration (not just mock), follow this:

1. Use structured JSON output
2. Each stage has its own schema
3. Include confidence scores
4. Provide explanations for every conclusion
5. Never claim 100% certainty

## Future Direction

Future versions may add:
- relationship graph
- long-term memory
- communication trend analysis
- personal growth layer
- deeper upload parsing
- richer professor, HR, teammate, and internship scenarios

These should be added only when they strengthen the core experience without turning the product into a CRM or generic chatbot.

## Current Priority

Focus on:
- Stage-based workflow
- Deep conflict analysis pattern
- Practical actionable advice
- Cleaner UX
- Lighter memory
- AI-native workspace feeling
- Mock-based development and testing

Avoid feature explosion. Preserve simplicity.
