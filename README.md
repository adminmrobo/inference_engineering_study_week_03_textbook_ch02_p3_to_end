**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 병목을 찾아라 — 인퍼런스러닝 3주차

**『Inference Engineering』 2장 2.3–2.5 인터랙티브 해설**

> GPU가 느릴 때 필요한 것은 더 빠른 요리사일까, 더 넓은 재료 통로일까?

▶ **바로 보기:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **같은 범위의 발표 슬라이드:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

글 · 안상선 ((주)M-Robo 대표)
원전 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2장

---

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 이번 주 자료 모음

| 자료 | 무엇 | 열기 |
|---|---|---|
| 읽기용 해설 | 아홉 걸음 인터랙티브 해설 (블로그) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 본 발표 슬라이드 | 본편 46장 + 부록 17장, 공장 비유·GPU 10종 대시보드 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 쉬운 가이드 | 도입 12장 + 핵심만 쉽게 17장(흰 배경, 초보자용) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "캐릭터 춤춰" GPU 시뮬레이터 | 춤 영상이 만들어지는 동안 GPU의 열·전력·시간·데드락·병목을 직접 일으켜 보는 5쪽 시뮬레이터, 연구실 캐릭터 튜토리얼 13단계, GitHub 아이디로 겨루는 명예의 전당, 3시간을 넘기면 폭발하는 조수의 인내심 게이지 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "캐릭터 춤춰" GPU 시뮬레이터 미리보기

생성형 AI에 "캐릭터 춤춰"라고 했을 때 GPU 안에서 무슨 일이 일어나는지 값을 직접 바꾸며 보는 실험실입니다. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![춤 이벤트 6칸: 프롬프트부터 완성 영상까지](images/sim_dance.webp)
**① 춤 이벤트 6칸.** 프롬프트 → 텍스트 인코더 → 동작 생성(막대 인형) → 포즈 맵(관절 13개) → 포즈 기반 생성(잡음이 걷힘) → 영상. 고른 GPU의 속도대로 칸이 하나씩 켜집니다.

![GPU 실물과 구조도](images/sim_gpu.webp)
**② GPU 실물 · 구조도.** Quadro RTX 5000이 14B 모델을 돌리는 중. SM 48칸이 열 색으로 깜박이고, VRAM이 모자라 24.7GB를 시스템 RAM에서 PCIe로 실어 옵니다. 실행 중인 커널, 병목 꼬리표, 온도·팬·전력이 함께 보입니다.

![조절판과 계기판](images/sim_ctl.webp)
**③ 조절판 · 계기판.** GPU 10종, 모델, 정밀도, 해상도, 단계, FlashAttention, 바깥 창고 쓰기(오프로딩), 동시 요청, 냉각을 바꾸면 전력·온도·VRAM·시간이 다시 계산됩니다.

![연구실 튜토리얼](images/sim_tut.webp)
**④ 연구실 튜토리얼.** 박사·조수·초파리 연구원·주판봇이 13단계로 안내합니다. "실험 1"을 누르면 RTX 5070에서 VRAM 부족(OOM)이 일어나 5번 칸부터 멈춥니다.

해 볼 수 있는 사건: VRAM 부족(OOM) · 데드락 · 열 제한(83°C, 클럭 −15%) · 3시간이 넘으면 폭발하는 조수의 인내심 · 처방(FlashAttention·FP8·적은 단계) · GPU 10종 비교 · 도전 모드("어쭈!" 360p → 4K)

## 이 페이지는

AI가 느릴 때 무엇을 고쳐야 하는지 아홉 단계로 나누어 설명합니다. GPU를 식당 주방에 비유해 계산 성능(요리사의 손)과 메모리 대역폭(재료 통로)이라는 두 자원을 먼저 익힙니다. 이어서 그림·영상 생성 AI가 일하는 방식을 보고, 어디가 막혔는지 재는 루프라인 그래프를 배웁니다. 마지막으로 가장 비싼 계산인 어텐션을 줄이는 방법을 정리합니다. 수식을 몰라도 슬라이더만 움직이면 따라올 수 있습니다.

진행은 연구실 네 캐릭터가 맡습니다. **박사**가 해설과 판정, **조수(하루)**가 실험과 숫자, **초파리 연구원**이 의심하는 쪽, **주판봇**이 큰 숫자에 거는 쪽입니다.

## 아홉 걸음

| # | 걸음 | 교재 | 핵심 한 줄 |
|---|---|---|---|
| ① | GPU 주방 둘러보기 | 2.4.1 | 계산 성능(FLOPS)과 메모리 대역폭, 두 자원이 있다 |
| ② | 잡음에서 그림으로 | 2.3, 그림 2.10 | 이미지는 잡음을 30–50번 고쳐 써서 만든다 |
| ③ | 잠재 공간과 두 번 계산 | 2.3 | 작게(128×128) 그리고, 단계마다 순전파 두 번. 디노이저 학습을 아주 쉽게: 정답을 아는 퀴즈, 칸 4개 손실 계산, 고르기(−log) vs 맞히기(차이²), 경사 하강 |
| ④ | 단계를 줄이면 | 2.3.2 | 퓨스텝 모델: 8단계 이하, 80–90% 빨라짐 |
| ⑤ | 영상은 시간까지 | 2.3.3 | 영상은 파라미터 3–5배, 잠재 정보 10–100배 |
| ⑥ | 어디가 막혔나 | 2.4.1, 그림 2.12–2.13 | 루프라인: 산술 강도 < ops:byte(H100 ≈ 295)면 메모리 병목 |
| ⑦ | 어텐션 계산표 | 2.4.2, 그림 2.14–2.18 | 책 예제(N=4096, d=128)의 산술 강도는 62 |
| ⑧ | 동선 줄이기 | 2.5 | FlashAttention(한 번에 처리), PagedAttention(KV 캐시를 칸 단위로) |
| ⑨ | 레시피 바꾸기 | 2.5 | 슬라이딩 윈도우(창 8K–32K), 선형 어텐션, 맘바 |

마지막에는 대결(연산 ×2 vs 대역폭 ×2), 정리, 지식 색인(#kg), 온톨로지·서지 꾸러미(#export)가 이어집니다.

## 쓰는 법

- **노란 점선 밑줄** 위에 마우스를 올리거나 누르면 뜻풀이가 나옵니다. 오른쪽 아래 도우미에서 밑줄 범위를 핵심 → 전체 → 끄기로 바꿀 수 있습니다.
- 걸음마다 맨 위 초록 상자에 **"이것만 기억하세요"** 한 줄이 있습니다.
- 퀴즈가 18개 있고, 오른쪽 아래에 읽은 곳과 퀴즈 진행이 표시됩니다.
- 파일 하나(`index.html`)로 동작하며 외부 스크립트를 쓰지 않습니다. 글꼴만 Google Fonts에서 받고, 오프라인이면 기본 글꼴로 열립니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 해설 페이지 본체 (단일 파일) |
| `IMG_03_bottlenecks.md` | 이미지 제작 명세서: 필요한 그림 전체, 프롬프트, 넣는 법 |
| `COVER_03_bottlenecks.md` | 표지(cover_03) 한 장을 Genspark에 맡기는 지시문 |
| `KG_03_registry_additions.json` | 지식 색인에서 시리즈 레지스트리에 더할 항목 |
| `images/` | 받은 그림을 넣는 폴더 (`images/README.md` 참고) |

## 그림 넣기

`images/`에 그림 여섯 장(표지 `cover_03`, 제목 배경 `bg_03`, ⑥ 칸 컷 `cut_03_lv6`, 아웃트로 `sc_03_outro`, 공유 미리보기 `og_03`, 썸네일 `thumb_03`)이 들어 있고 페이지가 자동으로 불러옵니다. 그림 파일이 없으면 CSS 대체 표지와 캐릭터 그림으로 그대로 동작합니다. 그림을 바꿀 때는 같은 이름으로 덮어쓰면 됩니다. 사양은 `IMG_03_bottlenecks.md`를 보세요.

## 출처와 표기

- 원전: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2장 2.3–2.5. 책의 그림 번호(2.10–2.18)는 그대로 쓰고 그림은 새로 그렸습니다.
- 책에서 온 숫자에는 각주 번호를 달았습니다. 번호가 없는 숫자는 설명을 위해 정한 값입니다.
- 캐릭터(박사·조수(하루)·초파리 연구원·주판봇) 기준 그림: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 각 주차 해설은 따로 읽을 수 있는 독립된 편입니다.

© 안상선 ((주)M-Robo)

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="zh"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="ja"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="uz"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

해 볼 수 있는 사건: VRAM 부족(OOM) · 데드락 · 열 제한(83°C, 클럭 −15%) · 3시간이 넘으면 폭발하는 조수의 인내심 · 처방(FlashAttention·FP8·적은 단계) · GPU 10종 비교 · 도전 모드("어쭈!" 360p → 4K)

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="zh"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="ja"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="uz"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="zh"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="ja"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="uz"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="zh"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="ja"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="uz"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

Sinab koʻrish mumkin boʻlgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik chegarasi (83°C, takt −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · davolash (FlashAttention, FP8, kam qadamlar) · 10 xil GPU solishtiruvi · jasorat rejimi ("ajoyib!" 360p → 4K)

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="zh"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="ja"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="uz"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

Sinab koʻrish mumkin boʻlgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik chegarasi (83°C, takt −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · davolash (FlashAttention, FP8, kam qadamlar) · 10 xil GPU solishtiruvi · jasorat rejimi ("ajoyib!" 360p → 4K)

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="zh"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="ja"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="uz"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3

**An interactive walkthrough of Chapter 2, Sections 2.3–2.5 of *Inference Engineering***

> When a GPU is slow, do you need a faster chef or a wider ingredient passage?

▶ **View it now:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Presentation slides for the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Written by Ahn Sangsun (CEO, M-Robo Inc.)
Source: Philip Kiely, *Inference Engineering* (Baseten Books, 2026), Chapter 2

---

## Languages

This series is available as the Korean original plus six foreign-language editions.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: the first time you open the Korean page, if your browser language is a supported one, you are taken to that edition. If you arrive at a translated page's address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Materials | What it is | Open |
|---|---|---|
| Reading guide | Nine-step interactive walkthrough (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Main presentation slides | Main part: 46 slides plus 17 in the appendix, factory analogy and a 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Easy guide | 12 intro slides plus 17 slides of the essentials made easy (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "Character dance" GPU simulator | A 5-page simulator where you trigger the GPU's heat, power, time, deadlocks, and bottlenecks yourself while a dance video is being made, a 13-step lab character tutorial, a hall of fame where you compete with your GitHub ID, and the Assistant's patience gauge, which explodes if you go past 3 hours | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Preview of the "Make the character dance" GPU simulator

A lab where you change the values yourself and see what happens inside the GPU when you tell a generative AI "make the character dance." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![The 6 dance-event stages: from prompt to finished video](images/sim_dance.webp)
**① The 6 dance-event stages.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise clears) → video. The stages light up one by one at the speed of the GPU you chose.

![The physical GPU and its block diagram](images/sim_gpu.webp)
**② The physical GPU and block diagram.** A Quadro RTX 5000 running a 14B model. The 48 SM blocks flicker in heat colors, and because VRAM runs short, 24.7GB is hauled in from system RAM over PCIe. The running kernel, the bottleneck tag, and temperature, fan, and power are all shown.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel and gauges.** Change the GPU (10 types), model, precision, resolution, steps, FlashAttention, offloading, concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, the Assistant, the Fruit Fly Researcher, and AbaBot guide you in 13 steps. Press "Experiment 1" and on an RTX 5070 you hit out-of-memory (OOM) and stop from stage 5 onward.

Events you can run into: out of VRAM (OOM) · deadlock · heat limit (83°C, clock −15%) · the assistant's patience blowing up after 3 hours · remedies (FlashAttention, FP8, fewer steps) · comparing 10 GPUs · challenge mode ("Ooh!" 360p → 4K)

## About this page

It explains in nine steps what you need to fix when AI is slow. Using a restaurant kitchen as an analogy for the GPU, you first get familiar with two resources: compute performance (the cook's hands) and memory bandwidth (the ingredient passage). Next you see how image and video generation AI works, then learn the roofline graph that measures where things are blocked. Finally it wraps up ways to cut down attention, the most expensive computation. You can follow along just by moving the sliders, even if you don't know the math.

The four lab characters run the show. The **Doctor** gives explanations and verdicts, the **Assistant (Haru)** handles experiments and numbers, the **Fruit Fly Researcher** is the skeptic, and **AbaBot** is the one who bets on big numbers.

## The nine steps

| # | Step | Textbook | One-line takeaway |
|---|---|---|---|
| ① | A tour of the GPU kitchen | 2.4.1 | There are two resources: compute performance (FLOPS) and memory bandwidth |
| ② | From noise to picture | 2.3, Figure 2.10 | An image is made by rewriting the noise 30–50 times |
| ③ | Latent space and computing twice | 2.3 | Draw small (128×128), and do two forward passes per step. Denoiser training made very easy: a quiz where you know the answer, a 4-cell loss calculation, choosing (−log) vs. guessing (difference²), gradient descent |
| ④ | Cutting the steps | 2.3.2 | Few-step models: 8 steps or fewer, 80–90% faster |
| ⑤ | Video adds time | 2.3.3 | Video has 3–5× the parameters and 10–100× the latent information |
| ⑥ | Where is it blocked | 2.4.1, Figures 2.12–2.13 | Roofline: if arithmetic intensity < ops:byte (H100 ≈ 295), it is memory-bound |
| ⑦ | Attention ledger | 2.4.2, Figures 2.14–2.18 | The book's example (N=4096, d=128) has an arithmetic intensity of 62 |
| ⑧ | Cutting the traffic | 2.5 | FlashAttention (process in one pass), PagedAttention (KV cache in blocks) |
| ⑨ | Changing the recipe | 2.5 | Sliding window (8K–32K window), linear attention, Mamba |

At the end come the Showdown (compute ×2 vs. bandwidth ×2), the wrap-up, the Knowledge index (#kg), and the Ontology & bibliography package (#export).

## How to use it

- Hover over or tap a **yellow dotted underline** to see a definition. With the helper at the bottom right you can switch the underline range between core → all → off.
- At the top of each step there is a green box with a one-line **"Remember just this."**
- There are 18 quizzes, and the bottom right shows where you've read and your quiz progress.
- It runs from a single file (`index.html`) and uses no external scripts. Only the fonts are fetched from Google Fonts; offline, it opens with the default font.

## File layout

| Files | Description |
|---|---|
| `index.html` | The walkthrough page itself (single file) |
| `IMG_03_bottlenecks.md` | Image production spec: all the images needed, prompts, and how to place them |
| `COVER_03_bottlenecks.md` | Instructions for handing the cover (cover_03) to Genspark |
| `KG_03_registry_additions.json` | Entries from the Knowledge index to add to the series registry |
| `images/` | Folder for the images you receive (see `images/README.md`) |

## Adding images

The `images/` folder holds six images (cover `cover_03`, title background `bg_03`, the ⑥ panel cut `cut_03_lv6`, outro `sc_03_outro`, share preview `og_03`, thumbnail `thumb_03`), and the page loads them automatically. If an image file is missing, the page still works with the CSS fallback cover and character art. To swap an image, just overwrite it under the same name. See `IMG_03_bottlenecks.md` for specs.

## Sources and notation

- Source: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, Sections 2.3–2.5. The book's figure numbers (2.10–2.18) are kept, and the figures were redrawn.
- Numbers that come from the book carry footnote numbers. Numbers without one are values chosen for explanation.
- Reference art for the characters (the Doctor, the Assistant (Haru), the Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Each weekly walkthrough is a standalone installment that can be read on its own.

© Ahn Sangsun (M-Robo Inc.)

---

<a id="zh"></a>

# 找瓶颈 — 推理学习第3周

**《Inference Engineering》第2章 2.3–2.5 互动解说**

> GPU 慢的时候，需要的是更快的厨师，还是更宽的食材通道？

▶ **直接查看：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同范围演示幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

作者 · Ahn Sangsun（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第2章

---

## 语言

本系列有韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步互动解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 正式演示幻灯片 | 正篇 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表盘 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 通俗指南 | 引言 12 页 + 重点通俗版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "角色跳舞" GPU 模拟器 | 可直接操作 GPU 的热量、功耗、时间、死锁和瓶颈的 5 页模拟器，实验室角色的 13 步教程，用 GitHub 账号比拼的名人堂，以及超过 3 小时就会爆炸的助手耐心条 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## "角色跳舞" GPU 模拟器预览

这是一个实验室，当你对生成式 AI 说"角色跳舞"时，可以直接调节数值，观察 GPU 内部发生了什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![舞蹈事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 舞蹈事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人） → 姿态图（13 个关节） → 基于姿态的生成（噪声逐渐去除） → 视频。所选 GPU 的速度决定格子点亮的节奏。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。SM 48 格按热量颜色闪烁，VRAM 不足时 24.7GB 从系统 RAM 经 PCIe 搬运。正在运行的内核、瓶颈标签、温度·风扇·功耗一并显示。

![调节板与仪表盘](images/sim_ctl.webp)
**③ 调节板 · 仪表盘。** 更换 GPU 10 种、模型、精度、分辨率、步数、FlashAttention、外部存储写入（卸载）、并发请求、散热，功耗·温度·VRAM·时间都会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝带你完成 13 步。点击"实验 1"，在 RTX 5070 上会因 VRAM 不足（OOM）从第 5 格开始停止。

可以体验的事件：显存不足（OOM）· 死锁 · 温度限制（83°C，频率 −15%）· 运行超过 3 小时后助手的耐心爆表 · 应对方案（FlashAttention、FP8、减少步数）· 10 款 GPU 对比 · 挑战模式（成功时喊“哇！” 360p → 4K）

## 本页

将 AI 变慢时该修什么，分为九个步骤讲解。先用餐厅厨房来比喻，认识计算性能（厨师的手）和内存带宽（食材通道）两种资源。接着看图像·视频生成 AI 是如何工作的，然后学习用于判断哪里卡住的 roofline 图。最后整理减少最昂贵计算——注意力的方法。不懂公式也能跟上，只需拖动滑块。

讲解由实验室四个角色负责。**博士**负责讲解和判定，**助手（Haru）**负责实验和数字，**果蝇研究员**负责怀疑，**算盘宝**则押注大数字。

## 九个步骤

| # | 步 | 教材 | 核心一句话 |
|---|---|---|---|
| ① | 参观 GPU 厨房 | 2.4.1 | 计算性能（FLOPS）与内存带宽，是两种资源 |
| ② | 从噪声到图像 | 2.3，图 2.10 | 图像是通过把噪声改写 30–50 次生成的 |
| ③ | 潜在空间与两次计算 | 2.3 | 缩小（128×128）来画，每步前向传播两次。用非常简单的方式理解去噪器训练：知道答案的小测验，4 格的损失计算，选择（−log）与命中（差²），梯度下降 |
| ④ | 减少步数时 | 2.3.2 | 快速步模型：8 步以内，快 80–90% |
| ⑤ | 视频还要考虑时间 | 2.3.3 | 视频参数量 3–5 倍，潜在信息 10–100 倍 |
| ⑥ | 哪里卡住了 | 2.4.1，图 2.12–2.13 | Roofline：算术强度 < ops:byte（H100 ≈ 295）时为内存瓶颈 |
| ⑦ | 注意力计算表 | 2.4.2，图 2.14–2.18 | 书中示例（N=4096, d=128）的算术强度为 62 |
| ⑧ | 减少路线 | 2.5 | FlashAttention（一次处理），PagedAttention（KV 缓存按槽位） |
| ⑨ | 改变配方 | 2.5 | 滑动窗口（窗口 8K–32K）、线性注意力、曼巴 |

最后是对决（计算 ×2 vs 带宽 ×2）、总结、知识索引（#kg）、本体·文献包（#export）。

## 使用方法

- 将鼠标移到**黄色虚线下划线**上或点击，即可看到释义。右下角助手可切换下划线范围：重点 → 全部 → 关闭。
- 每个步骤顶部绿色框里都有 **"只需记住这一句"**。
- 共有 18 道小测验，右下角会显示阅读进度和测验进度。
- 只需一个文件（`index.html`）即可运行，不使用外部脚本。仅字体从 Google Fonts 加载，离线时以默认字体打开。

## 文件构成

| 文件 | 说明 |
|---|---|
| `index.html` | 解说页面主体（单文件） |
| `IMG_03_bottlenecks.md` | 图片制作规格书：所需全部图片、提示词、放置方法 |
| `COVER_03_bottlenecks.md` | 请 Genspark 制作封面（cover_03）一张的指令 |
| `KG_03_registry_additions.json` | 要加入知识索引系列注册表的条目 |
| `images/` | 放置收到图片的文件夹（参见 `images/README.md`） |

## 放置图片

`images/` 中包含六张图（封面 `cover_03`、标题背景 `bg_03`、⑥ 格裁剪 `cut_03_lv6`、结尾 `sc_03_outro`、分享预览 `og_03`、缩略图 `thumb_03`），页面会自动加载。即使没有图片文件，也会以 CSS 替代封面和角色图正常运行。替换图片时用相同名称覆盖即可。规格见 `IMG_03_bottlenecks.md`。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.3–2.5。书中图号（2.10–2.18）原样保留，图片为重新绘制。
- 来自书中的数字标注了脚注编号。没有编号的数字是为说明而设定的值。
- 角色（博士·助手（Haru）·果蝇研究员·算盘宝）参考图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各周解说均为可独立阅读的单元。

© Ahn Sangsun ((株)M-Robo)

---

<a id="ja"></a>

# ボトルネックを探せ — 推論ラーニング3週目

**『Inference Engineering』 2章 2.3–2.5 インタラクティブ解説**

> GPUが遅いとき必要なのは、速い料理人だろうか、広い材料通路だろうか？

▶ **すぐ見る:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **同じ範囲の発表スライド:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

文 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2章

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスや、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 何か | 開く |
|---|---|---|
| 読み物の解説 | 9段階のインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編46枚 + 付録17枚、工場の比喩・GPU 10種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| やさしいガイド | 導入12枚 + 要点だけやさしく17枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| 「キャラクター踊って」GPUシミュレーター | 踊り動画が作られる間に、GPUの熱・電力・時間・デッドロック・ボトルネックを自分で起こして確かめる5ページのシミュレーター、研究室のキャラクターによる13段階のチュートリアル、GitHubのIDで競う殿堂、3時間を超えると爆発する助手の忍耐ゲージ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 「キャラクター踊って」GPUシミュレーターのプレビュー

生成AIに「キャラクター踊って」と頼んだとき、GPUの中で何が起きるのかを値を変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![踊りイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① 踊りイベント6マス。** プロンプト → テキストエンコーダ → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが取れる）→ 動画。選んだGPUの速さでマスが一つずつ点灯します。

![GPUの実物と構造図](images/sim_gpu.webp)
**② GPUの実物・構造図。** Quadro RTX 5000が14Bモデルを動かし中。SM 48マスが熱の色で点滅し、VRAMが足りず24.7GBをシステムRAMからPCIeで運んでいます。実行中のカーネル、ボトルネックの印、温度・ファン・電力が一緒に見えます。

![操作盤と計器盤](images/sim_ctl.webp)
**③ 操作盤・計器盤。** GPU 10種、モデル、精度、解像度、ステップ、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと、RTX 5070でVRAM不足（OOM）が起き、5マス目から止まります。

起こりうる出来事：VRAM不足（OOM）・デッドロック・熱制限（83°C、クロック −15%）・3時間を超えると爆発する助手の忍耐力・対処法（FlashAttention・FP8・ステップ数の削減）・GPU 10種の比較・チャレンジモード（「おお！」360p → 4K）

## このページは

AIが遅いとき何を直すべきかを、9段階に分けて説明します。GPUを厨房に例えて、計算性能（料理人の手）とメモリ帯域（材料の通路）という2つの資源をまず理解します。続いて画像・動画生成AIの働き方を見て、どこで詰まっているかを測るルーフラインのグラフを学びます。最後に、最も高くつく計算であるアテンションを減らす方法をまとめます。数式が分からなくてもスライダーを動かせば付いてこられます。

進行は研究室の4人のキャラクターが担当します。**博士**が解説と判定、**助手（ハル）**が実験と数字、**ショウジョウバエ研究員**が疑う側、**アバボット**が大きな数字に賭ける側です。

## 9つのステップ

| # | 段階 | 教材 | 要点一行 |
|---|---|---|---|
| ① | GPU厨房を見渡す | 2.4.1 | 計算性能（FLOPS）とメモリ帯域、2つの資源がある |
| ② | ノイズから絵へ | 2.3、図2.10 | 画像はノイズを30–50回直して作られる |
| ③ | 潜在空間と2回の計算 | 2.3 | 小さく（128×128）描き、ステップごとに順伝播を2回。ディノイザーの学習を簡単に：正解が分かるクイズ、マス4つの損失計算、選ぶ（−log）と当てる（差²）、勾配降下 |
| ④ | ステップを減らすと | 2.3.2 | ワンステップモデル：8ステップ以下、80–90%速くなる |
| ⑤ | 動画は時間まで | 2.3.3 | 動画はパラメータ3–5倍、潜在情報10–100倍 |
| ⑥ | どこで詰まるか | 2.4.1、図2.12–2.13 | ルーフライン：演算強度 < ops:byte（H100 ≈ 295）ならメモリボトルネック |
| ⑦ | アテンションの計算表 | 2.4.2、図2.14–2.18 | 本の例（N=4096、d=128）の演算強度は62 |
| ⑧ | 動線を減らす | 2.5 | FlashAttention（一度に処理）、PagedAttention（KVキャッシュをマス単位で） |
| ⑨ | レシピを変える | 2.5 | スライディングウィンドウ（窓8K–32K）、線形アテンション、マンバ |

最後には対決（演算 ×2 vs 帯域 ×2）、整理、知識索引（#kg）、オントロジー・書誌パッケージ（#export）が続きます。

## 使い方

- **黄色い点線の下線**の上にマウスを置くかタップすると意味が出ます。右下の補助から下線の範囲を「要点 → 全体 → オフ」に変えられます。
- 各ステップの一番上の緑の箱に**「これだけ覚えてください」**の一行があります。
- クイズは18問あり、右下に読んだ場所とクイズの進み具合が表示されます。
- ファイル1つ（`index.html`）で動き、外部スクリプトは使いません。フォントだけGoogle Fontsから取得し、オフラインなら標準フォントで開きます。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | 解説ページ本体（単一ファイル） |
| `IMG_03_bottlenecks.md` | 画像制作の仕様書：必要な図すべて、プロンプト、入れ方 |
| `COVER_03_bottlenecks.md` | 表紙（cover_03）1枚をGensparkに任せる指示文 |
| `KG_03_registry_additions.json` | 知識索引に、シリーズ登録簿へ加える項目 |
| `images/` | 受け取った図を入れるフォルダ（`images/README.md`参照） |

## 図の入れ方

`images/`に図6枚（表紙 `cover_03`、タイトル背景 `bg_03`、⑥マスのカット `cut_03_lv6`、エンディング `sc_03_outro`、共有プレビュー `og_03`、サムネイル `thumb_03`）が入っていて、ページが自動で読み込みます。図ファイルがなくても、CSSの代替表紙とキャラクター画像でそのまま動きます。図を変えるときは同じ名前で上書きしてください。仕様は `IMG_03_bottlenecks.md` を見てください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2章 2.3–2.5。本の図番号（2.10–2.18）はそのまま使い、図は新たに描き直しました。
- 本から来た数字には脚注番号を付けました。番号のない数字は説明のために決めた値です。
- キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- 各週の解説は、別々に読める独立した編です。

© 安相善 ((株)M-Robo)

---

<a id="uz"></a>

# Tiqilinchni top — Inference Learning 3-hafta

**«Inference Engineering» 2-bob 2.3–2.5 interaktiv sharh**

> GPU sekin boʻlganda tezroq oshpazmi kerak, yoki kengroq ozuqa yoʻlagimi?

▶ **Darhol koʻrish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Shu qamrovdagi taqdimot slaydlari:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Manba · Philip Kiely, «Inference Engineering» (Baseten Books, 2026) 2-bob

---

## Til

Bu seriyani koreys asl nusxasi va oltita chet tili versiyasida koʻrish mumkin.

- Tanlash: ekranning eng yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻngdagi 🌐 banneridan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan til boʻlsa, oʻsha til versiyasiga oʻtiladi. Tarjima versiyasi manzili bilan kirsangiz, shundayligicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, shu tilda darhol ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Darhol koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Darhol koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Materiallar | Nima | Ochish |
|---|---|---|
| Oʻqish uchun izoh | Toʻqqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Asosiy taqdimot slaydlari | Asosiy qism 46 bob + ilova 17 bob, zavod taxmini va 10 xil GPU paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Oson qoʻllanma | Kirish 12 bob + faqat asosiysini oddiy qilib 17 bob (oq fon, yangi boshlovchilar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| «Qahramon raqsga tushsin» GPU simulyatori | Raqs videosi yaratilayotganda GPU ning issiqligi, quvvati, vaqti, deadlock va tiqilinchlarini oʻzingiz chaqirib koʻradigan 5 sahifali simulyator, laboratoriya qahramonlari bilan 13 bosqichli oʻquv qoʻllanma, GitHub ID bilan bellashadigan shon-sharaf zali, 3 soatdan oshsa portlaydigan yordamchining sabr shkalasi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## «Qahramon, raqsga tush» GPU simulyatorining koʻrinishi

Generativ AIga «qahramon, raqsga tush» desangiz, GPU ichida nima sodir boʻlishini qiymatlarni oʻzingiz oʻzgartirib koʻradigan laboratoriya. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![Raqs hodisasining 6 katagi: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs hodisasining 6 katagi.** Prompt → matn enkoderi → harakat yaratish (cho'p odamcha) → poza xaritasi (13 bogʻim) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligiga qarab kataklar birma-bir yonadi.

![GPUning real koʻrinishi va tuzilma sxemasi](images/sim_gpu.webp)
**② GPU real koʻrinishi · tuzilma sxemasi.** Quadro RTX 5000 14B modelni ishlatmoqda. 48 ta SM katagi issiqlik rangida miltillaydi, VRAM yetmagani uchun 24,7GB tizim RAMidan PCIe orqali tashiladi. Ishlayotgan kernel, tiqilinch yorligʻi, harorat, ventilyator va quvvat birga koʻrinadi.

![Boshqaruv paneli va oʻlchagichlar](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchagich paneli.** 10 xil GPU, model, aniqlik, ruxsat, bosqich, FlashAttention, tashqi omborga yozish (offloading), bir vaqtdagi soʻrovlar va sovitishni oʻzgartirsangiz, quvvat, harorat, VRAM va vaqt qayta hisoblanadi.

![Laboratoriya oʻquv qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya oʻquv qoʻllanmasi.** Doktor, yordamchi, Meva pashshasi tadqiqotchisi va AbaBot 13 bosqichda yoʻl koʻrsatadi. «1-tajriba»ni bossangiz, RTX 5070 da VRAM yetishmaydi (OOM) va 5-katakdan toʻxtaydi.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Bu sahifa

AI sekin boʻlganda nimani tuzatish kerakligini toʻqqiz bosqichda tushuntiradi. GPUni restoran oshxonasiga oʻxshatib, avval ikki resurs — hisoblash quvvati (oshpazning qoʻli) va xotira oʻtkazish qobiliyati (ingredient yoʻlagi) bilan tanishamiz. Keyin rasm va video yaratuvchi AI qanday ishlashini koʻramiz, qayeri tiqilganini oʻlchaydigan roofline grafigini oʻrganamiz. Oxirida eng qimmat hisob — attentionni kamaytirish usullarini jamlaymiz. Formulalarni bilmasangiz ham, slayderlarni siljitsangiz yetarli.

Yetaklovchi — laboratoriyaning toʻrt qahramoni. **Doktor** sharh va hukm, **yordamchi (Haru)** tajriba va raqamlar, **Meva pashshasi tadqiqotchisi** shubha qiluvchi, **AbaBot** katta raqamga tikuvchi tomon.

## Toʻqqiz qadam

| # | Qadam | Darslik | Asosiy bir qator |
|---|---|---|---|
| ① | GPU oshxonasini aylanib koʻrish | 2.4.1 | Ikki resurs bor: hisoblash quvvati (FLOPS) va xotira oʻtkazish qobiliyati |
| ② | Shovqindan rasmga | 2.3, 2.10-rasm | Rasm shovqinni 30–50 marta qayta yozib yaratiladi |
| ③ | Latent fazo va ikki marta hisoblash | 2.3 | Kichik (128×128) chizib, har bosqichda ikki forward pass. Denoyzer oʻqitilishi juda oson: javobi maʼlum viktorina, 4 katakli yoʻqotish hisobi, tanlash (−log) va topish (farq²), gradient tushish |
| ④ | Bosqichni kamaytirsak | 2.3.2 | Few-step model: 8 bosqich yoki undan kam, 80–90% tezroq |
| ⑤ | Video vaqtni ham oʻz ichiga oladi | 2.3.3 | Videoda parametrlar 3–5 baravar, latent maʼlumot 10–100 baravar |
| ⑥ | Qayeri tiqilgan | 2.4.1, 2.12–2.13-rasmlar | Roofline: arifmetik intensivlik < ops:byte (H100 ≈ 295) boʻlsa xotira tiqilinchi |
| ⑦ | Attention hisob jadvali | 2.4.2, 2.14–2.18-rasmlar | Kitobdagi misolning (N=4096, d=128) arifmetik intensivligi 62 |
| ⑧ | Yoʻlni qisqartirish | 2.5 | FlashAttention (bir yoʻla qayta ishlash), PagedAttention (KV keshni katak-katak) |
| ⑨ | Retseptni oʻzgartirish | 2.5 | Sirg‘aluvchi oyna (8K–32K), chiziqli attention, Mamba |

Oxirida Bellashuv (hisoblash ×2 vs oʻtkazish qobiliyati ×2), xulosa, Bilimlar indeksi (#kg), Ontologiya va bibliografiya toʻplami (#export) davom etadi.

## Qanday foydalanish

- **Sariq nuqtali chiziq** ustiga sichqonchani olib borsangiz yoki bossangiz, izoh chiqadi. Pastki oʻngdagi yordamchidan chiziq qamrovini asosiy → hammasi → oʻchirish qilib oʻzgartirish mumkin.
- Har qadamning eng tepasidagi yashil qutida **«Faqat shuni eslab qoling»** degan bir qator bor.
- 18 ta viktorina bor, pastki oʻngda oʻqilgan joy va viktorina jarayoni koʻrsatiladi.
- Bitta fayl (`index.html`) bilan ishlaydi va tashqi skriptlardan foydalanmaydi. Faqat shrift Google Fontsdan olinadi, oflayn boʻlsa standart shrift bilan ochiladi.

## Fayllar tarkibi

| Fayllar | Tavsif |
|---|---|
| `index.html` | Sharh sahifasining oʻzagi (yagona fayl) |
| `IMG_03_bottlenecks.md` | Rasm tayyorlash spetsifikatsiyasi: barcha kerakli rasmlar, promptlar, joylashtirish usuli |
| `COVER_03_bottlenecks.md` | Muqovani (cover_03) Gensparkka topshirish koʻrsatmasi |
| `KG_03_registry_additions.json` | Bilimlar indeksidan seriya reyestriga qoʻshiladigan band |
| `images/` | Olingan rasmlar joylanadigan papka (`images/README.md` ga qarang) |

## Rasm joylash

`images/` ichida oltita rasm (muqova `cover_03`, sarlavha foni `bg_03`, ⑥-katak kadri `cut_03_lv6`, outro `sc_03_outro`, ulashish koʻrinishi `og_03`, eskiz `thumb_03`) bor va sahifa ularni avtomatik yuklaydi. Rasm fayllari boʻlmasa, CSS muqova va qahramon rasmlari bilan shundayligicha ishlaydi. Rasmni almashtirishda bir xil nom bilan ustiga yozing. Spetsifikatsiya uchun `IMG_03_bottlenecks.md` ga qarang.

## Manba va belgilash

- Manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.3–2.5. Kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz ishlatildi, rasmlar yangidan chizildi.
- Kitobdan olingan raqamlarga izoh raqami qoʻyilgan. Raqamsiz sonlar tushuntirish uchun belgilangan qiymatlar.
- Qahramonlar (Doktor·Yordamchi (Haru)·Meva pashshasi tadqiqotchisi·AbaBot) asosiy rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Har bir hafta sharhi alohida oʻqiladigan mustaqil qism.

© Ahn Sangsun (M-Robo)

---

<a id="ru"></a>

# Найди узкое место — Inference Learning, неделя 3

**Интерактивный разбор глав 2.3–2.5 из главы 2 «Inference Engineering»**

> Когда GPU медленный, что нужно: более быстрый повар или более широкий проход для продуктов?

▶ **Смотреть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Слайды презентации по тому же материалу:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Автор · Ahn Sangsun (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите язык в 🌐 списке языка в верхнем меню или в 🌐 баннере справа внизу. Выбранный язык запоминается в браузере.
- Автопереключение: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправят на эту языковую версию. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Если добавить в конец адреса, например, `?lang=en`, страница сразу откроется на этом языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Смотреть сразу |
|---|---|---|
| 한국어 | `index.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материалы | Что это | Открыть |
|---|---|---|
| Разбор для чтения | Интерактивный разбор в девять шагов (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды доклада | Основной выпуск — 46 слайдов + приложение — 17 слайдов, заводская аналогия, дашборд из 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Простой гид | Вступление — 12 слайдов + самое главное просто — 17 слайдов (белый фон, для новичков) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Симулятор GPU «Персонажи танцуют» | Симулятор GPU на 5 страниц, где пока создаётся танцевальное видео, можно самому вызвать нагрев, потребление энергии, время, взаимные блокировки и узкие места GPU; обучение с персонажами лаборатории в 13 шагов; зал славы, где соревнуются по GitHub-логинам; шкала терпения ассистента, которая взрывается после 3 часов | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Превью GPU-симулятора «Персонаж, танцуй»

Лаборатория, где можно самому менять значения и смотреть, что происходит внутри GPU, когда вы говорите генеративному ИИ «Персонаж, танцуй». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ячеек танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① 6 ячеек танцевального события.** Промпт → текстовый энкодер → генерация движения (человечек из палочек) → карта поз (13 суставов) → генерация по позе (шум убирается) → видео. Ячейки загораются одна за другой со скоростью выбранного GPU.

![Реальный вид GPU и схема его устройства](images/sim_gpu.webp)
**② Реальный вид GPU · схема устройства.** Quadro RTX 5000 запускает модель на 14B. 48 ячеек SM мигают цветом нагрева, а так как VRAM не хватает, 24,7 ГБ подгружаются из системной RAM по PCIe. Видны исполняемое ядро, метка узкого места, а также температура, вентилятор и мощность.

![Панель управления и приборная панель](images/sim_ctl.webp)
**③ Панель управления · приборная панель.** Если менять GPU (10 видов), модель, точность, разрешение, шаги, FlashAttention, использование внешнего склада (оффлоадинг), одновременные запросы и охлаждение, мощность, температура, VRAM и время пересчитываются.

![Обучение в лаборатории](images/sim_tut.webp)
**④ Обучение в лаборатории.** Доктор, ассистент, Исследователь-дрозофила и АбаБот ведут вас через 13 шагов. Если нажать «Эксперимент 1», на RTX 5070 не хватит VRAM (OOM), и всё остановится с ячейки 5.

Что можно попробовать: нехватка VRAM (OOM) · дедлок · ограничение по нагреву (83°C, частота −15%) · терпение ассистента лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Эта страница

объясняет в девять этапов, что нужно чинить, когда ИИ работает медленно. Сначала, сравнив GPU с кухней ресторана, мы осваиваем два ресурса: вычислительную мощность (руки повара) и пропускную способность памяти (проход для продуктов). Затем смотрим, как работает ИИ для генерации картинок и видео, и изучаем график roofline, измеряющий, где затор. В конце собраны способы сократить внимание — самое дорогое вычисление. Формул знать не нужно: достаточно двигать ползунки.

Ведут вас четверо персонажей лаборатории. **Доктор** — объяснения и вердикты, **ассистент (Хару)** — эксперименты и цифры, **Исследователь-дрозофила** — сомневающаяся сторона, **АбаБот** — тот, кто ставит на большие числа.

## Девять шагов

| # | Шаг | Учебник | Суть в одной строке |
|---|---|---|---|
| ① | Осмотр кухни GPU | 2.4.1 | Есть два ресурса: вычислительная мощность (FLOPS) и пропускная способность памяти |
| ② | От шума к картинке | 2.3, рис. 2.10 | Изображение создаётся 30–50 исправлениями шума |
| ③ | Латентное пространство и два вычисления | 2.3 | Рисуем в малом размере (128×128), на каждом шаге два прямых прохода. Обучение денойзера очень просто: викторина, где известен ответ, расчёт потерь на 4 клетках, выбор (−log) против угадывания (разность²), градиентный спуск |
| ④ | Если сократить шаги | 2.3.2 | Few-step модели: 8 шагов или меньше, ускорение на 80–90% |
| ⑤ | Видео — это ещё и время | 2.3.3 | У видео параметров в 3–5 раз больше, а латентной информации в 10–100 раз больше |
| ⑥ | Где затор | 2.4.1, рис. 2.12–2.13 | Roofline: если арифметическая интенсивность < ops:byte (H100 ≈ 295), то узкое место — память |
| ⑦ | Таблица вычислений внимания | 2.4.2, рис. 2.14–2.18 | Арифметическая интенсивность в примере из книги (N=4096, d=128) равна 62 |
| ⑧ | Сократить перемещения данных | 2.5 | FlashAttention (обработка за один проход), PagedAttention (KV-кэш по ячейкам) |
| ⑨ | Поменять рецепт | 2.5 | Скользящее окно (окно 8K–32K), линейное внимание, Mamba |

В конце идут Поединок (вычисления ×2 против пропускной способности ×2), итоги, Указатель знаний (#kg) и Пакет онтологии и библиографии (#export).

## Как пользоваться

- Если навести мышь на **жёлтое пунктирное подчёркивание** или нажать на него, появится пояснение. В помощнике справа внизу можно переключать охват подчёркиваний: главное → всё → выкл.
- На каждом шаге в зелёном блоке вверху есть строка **«Запомните только это»**.
- Есть 18 вопросов викторины; справа внизу показаны прочитанные места и ход викторины.
- Всё работает из одного файла (`index.html`) и не использует внешних скриптов. Только шрифты загружаются из Google Fonts, а без интернета открывается стандартный шрифт.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Сама страница разбора (один файл) |
| `IMG_03_bottlenecks.md` | Спецификация изображений: все нужные картинки, промпты, как их вставлять |
| `COVER_03_bottlenecks.md` | Инструкция для Genspark по одной обложке (cover_03) |
| `KG_03_registry_additions.json` | Запись, которую нужно добавить в реестр серии из Указателя знаний |
| `images/` | Папка, куда кладут полученные картинки (см. `images/README.md`) |

## Как вставить картинки

В `images/` лежат шесть картинок (обложка `cover_03`, фон заголовка `bg_03`, врезка к ячейке ⑥ `cut_03_lv6`, аутро `sc_03_outro`, превью для публикации `og_03`, миниатюра `thumb_03`), и страница подгружает их автоматически. Если файлов нет, страница работает как есть, с обложкой и картинками персонажей из CSS. Чтобы заменить картинку, перезапишите файл с тем же именем. Спецификацию смотрите в `IMG_03_bottlenecks.md`.

## Источники и обозначения

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, 2.3–2.5. Номера рисунков книги (2.10–2.18) сохранены, сами рисунки нарисованы заново.
- Числа из книги снабжены номерами сносок. Числа без номера выбраны для наглядности.
- Эталонные изображения персонажей (Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Разбор каждой недели — отдельный выпуск, который можно читать независимо.

© Ahn Sangsun (M-Robo)

---

<a id="vi"></a>

# Tìm ra nút thắt cổ chai — Inference Learning Tuần 3

**Giải thích tương tác Chương 2, mục 2.3–2.5 của 『Inference Engineering』**

> Khi GPU chậm, cần đầu bếp nhanh hơn hay lối đưa nguyên liệu rộng hơn?

▶ **Xem ngay:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/
▶ **Slide thuyết trình cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguồn gốc · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) Chương 2

---

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp chọn ngôn ngữ 🌐 trên menu ở đầu màn hình hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ của trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ của bản dịch thì mở nguyên như vậy.
- Thêm vào cuối địa chỉ như `?lang=en` thì sẽ mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_textbook_ch02_p3_to_end/index.vi.html) |
<!-- /i18n:langtable -->

## Bộ tài liệu của tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài đọc | Giải thích tương tác chín bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình | Phần chính 46 chương + phụ lục 17 chương, ẩn dụ nhà máy · bảng điều khiển 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| Hướng dẫn dễ | Phần mở đầu 12 chương + phần cốt lõi dễ hiểu 17 chương (nền trắng, dành cho người mới) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| Mô phỏng GPU "nhân vật nhảy" | Trình mô phỏng 5 trang để bạn tự gây ra nhiệt, điện năng, thời gian, deadlock và nút thắt cổ chai của GPU trong lúc video nhảy múa được tạo ra, hướng dẫn 13 bước với nhân vật phòng thí nghiệm, bảng danh dự đua bằng ID GitHub, và thanh kiên nhẫn của trợ lý sẽ nổ tung nếu vượt quá 3 giờ | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## Xem trước trình mô phỏng GPU "Nhân vật nhảy đi"

Đây là phòng thí nghiệm nơi bạn tự đổi các giá trị để xem điều gì xảy ra bên trong GPU khi bạn bảo AI tạo sinh "Nhân vật nhảy đi". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![6 ô sự kiện nhảy múa: từ prompt đến video hoàn chỉnh](images/sim_dance.webp)
**① 6 ô sự kiện nhảy múa.** Prompt → bộ mã hóa văn bản → tạo chuyển động (người que) → bản đồ tư thế (13 khớp) → tạo ảnh dựa trên tư thế (nhiễu dần tan) → video. Các ô sáng lên lần lượt theo tốc độ của GPU đã chọn.

![GPU thực tế và sơ đồ cấu trúc](images/sim_gpu.webp)
**② GPU thực tế · sơ đồ cấu trúc.** Quadro RTX 5000 đang chạy mô hình 14B. 48 ô SM nhấp nháy theo màu nhiệt, và vì thiếu VRAM nên 24.7GB được chuyển từ RAM hệ thống qua PCIe. Bạn có thể thấy kernel đang chạy, nhãn nút thắt cổ chai, nhiệt độ, quạt và điện năng.

![Bảng điều chỉnh và đồng hồ](images/sim_ctl.webp)
**③ Bảng điều chỉnh · đồng hồ.** Khi bạn đổi 10 loại GPU, mô hình, độ chính xác, độ phân giải, số bước, FlashAttention, dùng kho ngoài (offloading), số yêu cầu đồng thời và làm mát, điện năng, nhiệt độ, VRAM và thời gian sẽ được tính lại.

![Hướng dẫn trong phòng thí nghiệm](images/sim_tut.webp)
**④ Hướng dẫn trong phòng thí nghiệm.** Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt qua 13 bước. Bấm "Thí nghiệm 1" thì trên RTX 5070 sẽ xảy ra thiếu VRAM (OOM) và dừng từ ô số 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý cạn kiệt sau 3 giờ · cách khắc phục (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · chế độ thử thách ("Ồ!" 360p → 4K)

## Trang này

giải thích theo chín bước việc cần sửa gì khi AI chạy chậm. Nó ví GPU như một căn bếp nhà hàng, trước hết làm quen với hai tài nguyên là hiệu năng tính toán (đôi tay người đầu bếp) và băng thông bộ nhớ (lối đi chở nguyên liệu). Tiếp đến là cách AI tạo ảnh và video làm việc, rồi học đồ thị roofline để đo xem chỗ nào bị nghẽn. Cuối cùng là tổng hợp các cách giảm cơ chế chú ý, phép tính đắt đỏ nhất. Bạn không cần biết công thức, chỉ cần kéo thanh trượt là theo kịp.

Bốn nhân vật trong phòng thí nghiệm dẫn dắt. **Tiến sĩ** giải thích và phán quyết, **Trợ lý (Haru)** làm thí nghiệm và đọc số liệu, **Nhà nghiên cứu Ruồi giấm** là phe hoài nghi, **AbaBot** là phe đặt cược vào những con số lớn.

## Chín bước

| # | Bước | Giáo trình | Ý chính một dòng |
|---|---|---|---|
| ① | Tham quan căn bếp GPU | 2.4.1 | Có hai tài nguyên: hiệu năng tính toán (FLOPS) và băng thông bộ nhớ |
| ② | Từ nhiễu đến hình ảnh | 2.3, Hình 2.10 | Ảnh được tạo bằng cách sửa lại nhiễu 30–50 lần |
| ③ | Không gian ẩn và tính hai lần | 2.3 | Vẽ nhỏ (128×128), mỗi bước lan truyền xuôi hai lần. Học bộ khử nhiễu thật dễ hiểu: câu đố đã biết đáp án, tính hàm mất mát với 4 ô, chọn (−log) so với đoán (hiệu²), hạ gradient |
| ④ | Khi giảm số bước | 2.3.2 | Mô hình ít bước: 8 bước trở xuống, nhanh hơn 80–90% |
| ⑤ | Video có cả thời gian | 2.3.3 | Video có tham số gấp 3–5 lần, thông tin ẩn gấp 10–100 lần |
| ⑥ | Chỗ nào bị nghẽn | 2.4.1, Hình 2.12–2.13 | Roofline: cường độ số học < ops:byte (H100 ≈ 295) thì là nghẽn bộ nhớ |
| ⑦ | Bảng tính chú ý | 2.4.2, Hình 2.14–2.18 | Cường độ số học của ví dụ trong sách (N=4096, d=128) là 62 |
| ⑧ | Rút ngắn đường đi | 2.5 | FlashAttention (xử lý một lượt), PagedAttention (chia KV cache theo ô) |
| ⑨ | Đổi công thức | 2.5 | Cửa sổ trượt (cửa sổ 8K–32K), attention tuyến tính, Mamba |

Ở cuối là Đối đầu (tính toán ×2 vs băng thông ×2), tổng kết, Chỉ mục tri thức (#kg), và Gói bản thể học · thư mục (#export).

## Cách dùng

- Đưa chuột lên hoặc bấm vào **chỗ gạch chân chấm vàng** thì sẽ hiện phần giải nghĩa. Ở trợ thủ góc dưới bên phải, bạn có thể đổi phạm vi gạch chân theo thứ tự cốt lõi → toàn bộ → tắt.
- Ở mỗi bước, trong hộp xanh trên cùng có một dòng **"Chỉ cần nhớ điều này"**.
- Có 18 câu đố, và góc dưới bên phải hiển thị phần đã đọc cùng tiến độ làm đố.
- Chỉ cần một tệp (`index.html`) là chạy, không dùng script bên ngoài. Chỉ phông chữ được tải từ Google Fonts, nếu ngoại tuyến thì mở bằng phông mặc định.

## Cấu trúc tệp

| Tệp | Mô tả |
|---|---|
| `index.html` | Thân trang giải thích (một tệp duy nhất) |
| `IMG_03_bottlenecks.md` | Bản đặc tả sản xuất hình ảnh: toàn bộ hình cần có, prompt, cách đưa vào |
| `COVER_03_bottlenecks.md` | Chỉ thị giao cho Genspark làm một tấm bìa (cover_03) |
| `KG_03_registry_additions.json` | Các mục cần thêm vào sổ đăng ký loạt bài từ chỉ mục tri thức |
| `images/` | Thư mục chứa hình nhận về (xem `images/README.md`) |

## Đưa hình vào

Trong `images/` có sáu hình (bìa `cover_03`, nền tiêu đề `bg_03`, cảnh cắt ô ⑥ `cut_03_lv6`, phần kết `sc_03_outro`, xem trước khi chia sẻ `og_03`, ảnh thu nhỏ `thumb_03`) và trang sẽ tự động tải. Nếu không có tệp hình, trang vẫn chạy bình thường với bìa thay thế bằng CSS và hình nhân vật. Khi muốn đổi hình, chỉ cần ghi đè bằng cùng tên. Xem thông số kỹ thuật ở `IMG_03_bottlenecks.md`.

## Nguồn và cách ghi

- Nguồn gốc: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chương 2 mục 2.3–2.5. Số hiệu hình của sách (2.10–2.18) được giữ nguyên còn hình được vẽ lại.
- Các con số lấy từ sách đều có đánh số chú thích. Những con số không có số chú thích là giá trị được đặt ra để minh họa.
- Hình tham chiếu các nhân vật (Tiến sĩ·Trợ lý (Haru)·Nhà nghiên cứu Ruồi giấm·AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
- Phần giải thích của mỗi tuần là một tập độc lập, có thể đọc riêng.

© Ahn Sangsun (M-Robo)
