一、项目概述

  1.1 项目定位

 DeckFlow：基于Eino框架的多Agent协作系统，能够将文档/文字智能转换为专业PPT，支持联网搜索、图片生成、用户交互式微调等功能。

 From Text to Deck, Effortlessly

  1.2 核心价值

  - 智能化：自动分析内容，智能决策是否需要补充资料
  - 可视化：自动生成配图，提升PPT视觉效果
  - 交互式：支持用户审核和微调，确保输出符合预期
  - 专业性：生成矢量图（SVG），保证图片质量

  二、系统架构

  2.1 整体架构图

  ┌─────────────────────────────────────────────────────┐
  │                   前端层（Web UI）                    │
  │  - 文档上传  - 进度展示  - 预览界面  - 微调工具      │
  └─────────────────────────────────────────────────────┘↓ HTTP/WebSocket
  ┌─────────────────────────────────────────────────────┐
  │                   API网关层                          │
  │  - 请求路由  - 认证鉴权  - 限流控制                │
  └─────────────────────────────────────────────────────┘
                           ↓
  ┌─────────────────────────────────────────────────────┐
  │              Eino Agent编排层（核心）                │
  │                                                      │
  │  ┌──────────────────────────────────────────┐      │
  │  │      SupervisorAgent（总协调者）          │      │
  │  └──────────────────────────────────────────┘      │
  │         ↓          ↓          ↓          ↓          │
  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │
  │  │文档解析 │ │内容分析 │ │大纲生成 │ │图片生成 │  │
  │  │ Agent  │ │ Agent  │ │ Agent  │ │ Agent  │  │
  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘  │
  │         ↓          ↓          │
  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
  │  │搜索Agent│ │SVG生成  │ │PPT组装  │ │质量检查 │  │
  │  ││ │ Agent  │ │ Agent  │ │ Agent  │  │
  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘  │
  └─────────────────────────────────────────────────────┘         ↓
  ┌─────────────────────────────────────────────────────┐
  │                   服务层                             │
  │  - LLM服务  - 图片生成  - 搜索服务  - 存储服务      │
  └─────────────────────────────────────────────────────┘

  2.2 Agent架构设计

  采用Graph编排 + 人机交互中断的架构：

  // 核心状态结构
  type PPTGenerationState struct {
      // 输入
      InputContent    string
      InputType       string  // "text" | "doc" | "pdf"

      // 阶段1: 内容分析
      ParsedContent   string
      NeedSearch      bool
      SearchKeywords  []string

      // 阶段2: 搜索和大纲
      SearchResults   stringOutline         *PPTOutline

      // 阶段3: 图片生成（人机交互点）
      ImagePrompts    []string
      GeneratedImages []ImageData
      UserApproved    bool
      UserFeedback    string

      // 阶段4: SVG和PPT
      SVGFiles        []string
      FinalPPT        string
  }

  三、技术栈

  3.1 后端技术栈

  ┌──────────┬─────────────────┬────────────────────┐
  │   层次   │    技术选型     │        说明        │
  ├──────────┼─────────────────┼────────────────────┤
  │ 核心框架 │ Eino (Go 1.21+) │ Agent编排框架      │
  ├──────────┼─────────────────┼────────────────────┤
  │ Web框架  │ Gin / Hertz     │ HTTP服务           │
  ├──────────┼─────────────────┼────────────────────┤
  │ 数据库   │ PostgreSQL 14+  │ 会话、历史存储     │
  ├──────────┼─────────────────┼────────────────────┤
  │ 缓存     │ Redis 7+        │ 会话状态、任务队列 │
  ├──────────┼─────────────────┼────────────────────┤
  │ 对象存储 │ MinIO / S3      │ 图片、SVG、PPT文件 │
  ├──────────┼─────────────────┼────────────────────┤
  │ 消息队列 │ RabbitMQ        │ 异步任务处理       │
  └──────────┴─────────────────┴────────────────────┘

  3.2 AI服务

  ┌──────────┬────────────────────┬─────────────────────────────┐
  │   服务   │        用途        │          模型选择           │
  ├──────────┼────────────────────┼─────────────────────────────┤
  │ 文本理解 │ 内容分析、大纲生成 │ GPT-4                       │
  ├──────────┼────────────────────┼─────────────────────────────┤
  │ 图片生成 │ 配图生成           │ DALL-E 3 / Stable Diffusion │
  ├──────────┼────────────────────┼─────────────────────────────┤
  │ 搜索增强 │ 联网搜索           │ Bing API / Google Search    │
  ├──────────┼────────────────────┼─────────────────────────────┤
  │ 文档解析 │ PDF/Word解析       │ PyMuPDF / Apache POI        │
  └──────────┴────────────────────┴─────────────────────────────┘

  3.3 前端技术栈

  - 框架：React 18 + TypeScript
  - UI库：Ant Design / Material-UI
  - 状态管理：Zustand / Redux Toolkit
  - 实时通信：WebSocket（进度推送）
  - 图片编辑：Fabric.js（微调工具）

  四、用户流程设计

  4.1 完整用户流程图

  用户上传文档/输入文字↓
      [解析内容]
           ↓
      显示解析结果
           ↓
      [内容分析] →判断是否需要搜索
           ↓
      需要搜索？
      ├─ 是 → [联网搜索] → 展示搜索结果 → 用户确认
      └─ 否 → 跳过
           ↓
      [生成大纲]
           ↓
      展示大纲预览
           ↓
      用户审核大纲
      ├─ 通过 → 继续
      └─ 修改 → 返回修改 → 重新生成
           ↓
      [生成图片提示词]
           ↓
      [批量生成图片]
           ↓
      展示图片预览（网格视图）
           ↓
      用户微调界面
      ├─ 重新生成某张图├─ 调整图片顺序
      ├─ 添加文字说明
      └─ 确认所有图片
           ↓
      [图片转SVG]
           ↓
      [组装PPT]
           ↓
      展示最终预览
           ↓
      用户下载PPT

  4.2 关键交互点

  交互点1：大纲审核
  - 展示：结构化大纲（标题、要点）
  - 操作：编辑、添加、删除章节
  - 确认：点击"确认大纲"继续

  交互点2：图片微调
  - 展示：所有生成的图片网格
  - 操作：
    - 单张重新生成（修改提示词）
    - 拖拽调整顺序
    - 裁剪/调整尺寸
    - 添加标注
  - 确认：点击"确认所有图片"继续

  五、Agent详细设计

  5.1 Agent架构

  采用Graph编排实现精确控制：

  // 创建主Graph
  graph := compose.NewGraph[*PPTGenerationState]()

  // 添加所有节点
  graph.AddLambdaNode("parse_document", parseDocumentNode)
  graph.AddLambdaNode("analyze_content", analyzeContentNode)
  graph.AddLambdaNode("search_web", searchWebNode)
  graph.AddLambdaNode("generate_outline", generateOutlineNode)
  graph.AddLambdaNode("wait_outline_approval", waitOutlineApprovalNode)  // 中断点
  graph.AddLambdaNode("generate_image_prompts", generateImagePromptsNode)
  graph.AddLambdaNode("generate_images", generateImagesNode)
  graph.AddLambdaNode("wait_image_approval", waitImageApprovalNode)      // 中断点
  graph.AddLambdaNode("convert_to_svg", convertToSVGNode)
  graph.AddLambdaNode("assemble_ppt", assemblePPTNode)

  // 定义流程
  graph.AddEdge("parse_document", "analyze_content")
  graph.AddConditionalEdge("analyze_content", routeSearchDecision)
  graph.AddEdge("search_web", "generate_outline")
  graph.AddEdge("generate_outline", "wait_outline_approval")
  graph.AddEdge("wait_outline_approval", "generate_image_prompts")
  // ... 更多边

  5.2 核心Agent实现

  Agent1: 文档解析Agent

  func parseDocumentNode(ctx context.Context, state *PPTGenerationState) (*PPTGenerationState, error) {
      switch state.InputType {
      case "text":
          state.ParsedContent = state.InputContent
      case "pdf":
          content, _ := parsePDF(state.InputContent)
          state.ParsedContent = content
      case "docx":
          content, _ := parseWord(state.InputContent)
          state.ParsedContent = content
      }
      return state, nil
  }

  Agent 2: 内容分析Agent

  func analyzeContentNode(ctx context.Context, state *PPTGenerationState) (*PPTGenerationState, error) {
      // 使用GPT分析内容
      chatModel := getChatModel()
      messages := []*schema.Message{
          schema.SystemMessage(`分析内容并判断是否需要联网搜索补充资料。

  判断标准:
  1. 内容涉及最新数据/新闻 → 需要搜索
  2. 内容需要权威数据支撑 → 需要搜索
  3. 内容已经完整详细 → 不需要搜索

  输出JSON格式:
  {
    "need_search": true/false,
    "reason": "原因说明",
    "keywords": ["关键词1", "关键词2"]
  }`),
          schema.UserMessage(state.ParsedContent),
      }

      result, _ := chatModel.Generate(ctx, messages)

      // 解析结果
      var analysis struct {
          NeedSearch bool     `json:"need_search"`
          Reason     string   `json:"reason"`
          Keywords   []string `json:"keywords"`
      }
      json.Unmarshal([]byte(result.Content), &analysis)

      state.NeedSearch = analysis.NeedSearch
      state.SearchKeywords = analysis.Keywords

      return state, nil
  }

  Agent 3: 大纲生成Agent

  func generateOutlineNode(ctx context.Context, state *PPTGenerationState) (*PPTGenerationState, error) {
      chatModel := getChatModel()

      // 构建上下文
      context := state.ParsedContent
      if state.SearchResults != "" {
          context += "\n\n补充资料:\n" + state.SearchResults
      }

      messages := []*schema.Message{
          schema.SystemMessage(`你是PPT大纲生成专家。

  要求:
  1. 生成5-10页的PPT大纲
  2. 每页包含: 标题、3-5个要点
  3. 逻辑清晰、层次分明
  4. 标注哪些页面需要配图

  输出JSON格式:
  {
    "title": "PPT总标题",
    "slides": [
      {
        "page": 1,
        "title": "页面标题",
        "points": ["要点1", "要点2"],
        "need_image": true,
        "image_description": "图片描述"
      }
    ]
  }`),
          schema.UserMessage(context),
      }

      result, _ := chatModel.Generate(ctx, messages)

      var outline PPTOutline
      json.Unmarshal([]byte(result.Content), &outline)
      state.Outline = &outline

      return state, nil
  }

  Agent 4: 人机交互中断节点

  func waitOutlineApprovalNode(ctx context.Context, state *PPTGenerationState) (*PPTGenerationState, error) {
      // 使用Eino的Interrupt机制
      return state, compose.NewInterrupt(
          "outline_approval",
          map[string]interface{}{
              "outline": state.Outline,
              "message": "请审核大纲，确认后继续",},
      )
  }

  //恢复时的处理
  func handleOutlineApproval(ctx context.Context, state *PPTGenerationState, approval *ApprovalData) error {
      if !approval.Approved {
          // 用户修改了大纲
          state.Outline = approval.ModifiedOutline
      }
      return nil
  }

  5.3 图片生成流程

  func generateImagesNode(ctx context.Context, state *PPTGenerationState) (*PPTGenerationState, error) {
      var images []ImageData

      // 并发生成所有图片
      for _, slide := range state.Outline.Slides {
          if !slide.NeedImage {
              continue
          }

          // 调用DALL-E
          imageURL, _ := generateImage(slide.ImageDescription)

          images = append(images, ImageData{
              SlideIndex:  slide.Page,
              URL:         imageURL,
              Description: slide.ImageDescription,
          })
      }

      state.GeneratedImages = images
      return state, nil
  }

  六、补充功能设计

  6.1 必要补充功能

  1. 模板系统

  - 功能：提供多种PPT模板（商务、学术、创意等）
  - 实现：预定义样式配置，应用到最终PPT

  2. 历史记录

  - 功能：保存用户的生成历史，支持恢复和编辑
  - 实现：PostgreSQL存储会话状态

  3. 批量处理

  - 功能：一次上传多个文档，批量生成PPT
  - 实现：使用Eino的BatchNode

  4. 导出格式

  - 功能：支持导出为PPTX、PDF、HTML
  - 实现：使用python-pptx、wkhtmltopdf

  5. 协作功能

  - 功能：多人协作编辑同一个PPT
  - 实现：WebSocket实时同步

  6.2 高级功能（V2.0）

  - AI配音：为PPT生成语音讲解
  - 动画效果：自动添加过渡动画
  - 数据可视化：自动识别数据生成图表
  - 品牌定制：企业Logo、配色方案

  七、API设计

  7.1 核心API

  POST /api/v1/ppt/create
  - 创建PPT生成任务
  - 输入: 文档/文字
  - 输出: task_id

  GET /api/v1/ppt/status/:task_id
  - 查询任务状态
  - 输出: 当前阶段、进度

  POST /api/v1/ppt/approve/outline
  - 审核大纲
  - 输入: task_id, outline_data, approved

  POST /api/v1/ppt/approve/images
  - 审核图片
  - 输入: task_id, image_ids, feedback

  POST /api/v1/ppt/regenerate/image
  - 重新生成单张图片
  - 输入: task_id, slide_index, new_prompt

  GET /api/v1/ppt/download/:task_id
  - 下载最终PPT

  7.2 WebSocket事件

  // 客户端订阅
  ws://api/v1/ppt/subscribe/:task_id

  // 服务端推送事件
  {"event": "progress",
    "stage": "generating_outline",
    "progress": 30,
    "message": "正在生成大纲..."
  }

  {
    "event": "interrupt",
    "type": "outline_approval",
    "data": { ... }
  }

  八、需求排期

  8.1 项目阶段划分

  Phase 1: MVP版本（4周）

  Week 1-2: 基础框架
  - Eino框架搭建
  - 基础Agent实现（文档解析、内容分析）
  - Graph流程编排
  - 数据库设计和搭建

  Week 3: 核心功能
  - 大纲生成Agent
  - 图片生成Agent
  - 人机交互中断机制
  - 基础前端界面

  Week 4: 集成测试
  - 端到端流程测试
  - Bug修复
  - 性能优化
  - MVP发布

  Phase 2: 完整版本（6周）

  Week 5-6: 增强功能
  - 联网搜索Agent
  - SVG生成优化
  - 多种PPT模板
  - 图片微调工具

  Week 7-8: 用户体验
  - 前端UI优化
  - 实时进度推送
  - 历史记录功能
  - 批量处理
  
  Week 9-10: 测试和优化
  - 压力测试
  - 用户测试
  - 性能调优
  - 正式发布

  Phase 3: 高级功能（4周）

  Week 11-12: 高级特性
  - AI配音
  - 动画效果
  - 数据可视化
  - 协作功能

  Week 13-14: 企业版
  - 品牌定制
  - 权限管理
  - 私有化部署
  - 企业版发布

  8.2 里程碑

  ┌──────────────┬─────────┬──────────────┐
  │    里程碑    │  时间   │    交付物    │
  ├──────────────┼─────────┼──────────────┤
  │ M1: 技术验证 │ Week 2  │ Eino框架Demo │
  ├──────────────┼─────────┼──────────────┤
  │ M2: MVP发布  │ Week 4  │ 基础功能可用 │
  ├──────────────┼─────────┼──────────────┤
  │ M3: Beta版本 │ Week 10 │ 完整功能     │
  ├──────────────┼─────────┼──────────────┤
  │ M4: 正式版本 │ Week 14 │ 企业级产品   │
  └──────────────┴─────────┴──────────────┘

  九、技术风险和应对

  9.1 主要风险

  ┌────────────────────┬──────┬───────────────────┐
  │        风险        │ 影响 │     应对措施      │
  ├────────────────────┼──────┼───────────────────┤
  │ 图片生成质量不稳定 │ 高   │ 多次生成+用户选择 │
  ├────────────────────┼──────┼───────────────────┤
  │ SVG转换失真        │ 中   │ 提供原图备选      │
  ├────────────────────┼──────┼───────────────────┤
  │ LLM成本过高        │ 高   │ 缓存+批量处理     │
  ├────────────────────┼──────┼───────────────────┤
  │ 并发性能瓶颈       │ 中   │ 异步队列+限流     │
  └────────────────────┴──────┴───────────────────┘

  9.2 性能指标

  - 响应时间：单个PPT生成 < 3分钟
  - 并发能力：支持100+并发任务
  - 成功率：> 95%
  - 用户满意度：> 4.5/5.0

  十、总结

  10.1 核心优势

  1. Eino框架：强大的Agent编排能力
  2. 人机协作：关键节点用户可介入
  3. 模块化设计：易于扩展和维护
  4. 智能决策：自动判断是否需要搜索

  10.2 下一步行动

  1. 立即开始：搭建Eino开发环境
  2. 技术验证：实现核心Agent原型
  3. 团队组建：2名后端 + 1名前端 + 1名AI工程师
  4. 资源准备：申请LLM API额度