---
name: short-video-master
description: "Bộ skill tổng hợp tạo mọi loại video short (TikTok, Reels, Shorts): code animation, AI cinematic, talking head, product demo, educational, storytelling, meme. Dùng khi cần làm video ngắn chất lượng cao, từ ý tưởng đến prompt/script/workflow hoàn chỉnh."
type: workflow
lifecycle: active
---

# Short Video Master — Cân mọi loại video short

Skill này biến AI agent thành studio làm video short hoàn chỉnh. Hỗ trợ mọi style: code/VS Code animation, AI cinematic, talking-head, product, educational, storytelling, trend.

## Khi nào kích hoạt
- User muốn làm TikTok / Reels / YouTube Shorts
- Yêu cầu code animation, VS Code aesthetic, AI video, explainer ngắn
- Cần script + visual direction + prompt + pipeline

## Workflow chuẩn (luôn tuân thủ)

1. **Clarify (tối đa 2 câu hỏi)**
   - Chủ đề / thông điệp chính
   - Style ưu tiên hoặc “bạn chọn”
   - Thời lượng mục tiêu (mặc định 15-30s) + tỷ lệ (mặc định 9:16)

2. **Chọn archetype**
   - Code / Dev aesthetic
   - AI Cinematic / VFX
   - Talking head / UGC
   - Product demo / SaaS
   - Educational / Explainer
   - Storytelling / Narrative
   - Meme / Trend

3. **Tạo gói hoàn chỉnh**
   - 5 hooks (spoken + on-screen text + first frame)
   - Script theo beat (0-3s, 3-15s, 15-end)
   - Visual direction chi tiết
   - Prompt AI video (nếu dùng generative)
   - Hoặc hướng dẫn code-based (Remotion / HTML / Manim)
   - Caption + hashtag + CTA
   - Checklist chất lượng

4. **Output format cố định**
   Luôn trả về theo cấu trúc dưới đây.

## Output Template bắt buộc

```
### Concept
- Title:
- Angle:
- Duration: Xs | Ratio: 9:16
- Style archetype:

### Hooks (5 options)
1. Spoken: ...
   On-screen: ...
   First frame: ...

### Script (beat-by-beat)
0:00-0:03 | HOOK
Visual: ...
Voice: ...

0:03-0:12 | VALUE
...

### Visual & Motion Direction
- Camera:
- Color / Lighting:
- Motion style:
- Key elements:

### Production Path
**Path A – AI Generative** (Kling / Luma / Runway / Grok / Pika)
Prompt chính:
Negative:
Tips:

**Path B – Code-based** (Remotion / HTML+GSAP / Manim)
Hướng dẫn ngắn:

### Caption & Distribution
Caption:
Hashtags:
CTA:

### Quality Checklist
- [ ] Hook < 3s
- [ ] Text readable sound-off
- [ ] Motion có purpose
- [ ] Không AI slop
```

## Anti-AI-Slop Rules (bắt buộc)
- Không dùng: “In this video”, “Let’s dive in”, “Game changer”, “Here’s the thing”
- Không list 3 từ lặp
- Mọi câu phải có visual tương ứng
- Hook phải pattern-interrupt hoặc specific

## Style Reference nhanh
Xem chi tiết trong:
- `references/code-animation.md`
- `references/ai-cinematic.md`
- `references/hooks-and-scripts.md`
- `references/production-paths.md`

## Quy tắc vàng
- Hook mạnh nhất ở 0-3 giây
- Mọi text trên màn hình giữ ≥ 1.5s
- Ưu tiên sound-off first (caption + text overlay)
- Duration: 15-45s tối ưu cho retention
