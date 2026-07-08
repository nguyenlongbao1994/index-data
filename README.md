# index-data
For copilot agents

# BE EQ Agent Knowledge Base

Repository này là nguồn tri thức chính cho **BE EQ troubleshooting, incident conversion, reporting, training, pattern analysis và Agent grounding**.

Mục tiêu:
- Hỗ trợ kỹ sư line debug issue nhanh hơn
- Chuẩn hóa cách mô tả **symptom / mechanism / root cause / action**
- Dùng làm **knowledge source** cho Agent / Copilot
- Hạn chế trả lời generic, nhầm case, hoặc reuse dữ liệu cũ
- Hỗ trợ phân tích cho **Watch** và **Hana**
- Tạo nền tảng chung cho:
  - line troubleshooting
  - incident writing
  - report review
  - readiness review
  - repeat prevention

---

## 1. Repository này dùng để làm gì

Repository này **không chỉ lưu issue history**. Repository này phải giúp kỹ sư và Agent:

1. hiểu đúng **failure mechanism**
2. phân biệt **machine failure** với:
   - process instability
   - sensor / detection gap
   - interface / communication failure
   - human operation error
   - transfer / positioning issue
   - capacity / readiness issue
   - system / traceability mismatch
3. tái sử dụng **failure patterns** đã từng xảy ra
4. viết report / incident / troubleshooting note theo cùng một chuẩn
5. tránh:
   - nhầm case
   - reuse case cũ
   - lệch slug giữa incident register và file detail
   - kết luận “machine breakdown” quá sớm

---

## 2. Core BE Principle

### 2.1 Main Process Flow
Water Clean → Baking → Plasma → Molding → Laser → Trend Dry Ice → Plasma → CPF → Curing → Jigsaw / Lasercut → Cutting Dry Ice → Tape → Sputter → AVI

> Lưu ý: trong thực tế line, một số flow có thể khác theo model / routing / automation design. Khi phân tích issue, luôn xét **upstream / downstream interaction**, không chỉ nhìn cục bộ theo station.

### 2.2 Main Troubleshooting Principle
Phần lớn lỗi **không phải machine breakdown**.

Nguồn lỗi chính thường đến từ:
- Process instability
- Sensor / detection gap
- Mechanical wear / misalignment
- System integration issue
- Human operation error
- Transfer / positioning issue
- Interface / communication failure
- Traceability / system-state mismatch
- Capacity / readiness mismatch

### 2.3 Typical Failure Chain
Typical chain thường gặp tại BE:

```text
Small issue
→ false clear / wrong timing / missing feedback
→ jam / collision / drop / stacking / defect
```

Ví dụ recurring chain trong line:
- downstream fail but upstream still run
- manual override trong khi transfer chưa complete
- machine physical OK nhưng upper system vẫn abnormal
- maintenance xong nhưng release / verify chưa hoàn chỉnh

### 2.4 Physical Reality First
Nguyên tắc quan trọng nhất:

```text
Physical reality > system assumption
```

Luôn kiểm tra trước:
- panel đã thật sự ra khỏi table chưa?
- carrier đã thật sự cleared chưa?
- conveyor / lift / ULD có thật sự chạy không?
- downstream có thật sự ready không?
- alarm chỉ clear ở machine hay đã clear ở upper system?

---

## 3. Current Watch Points

### Cold Jet #22
- Output / weight có hiện tượng tụt dưới spec
- Hướng nghi chính:
  - dry ice quality variation
  - partial nozzle freezing
  - CDA fluctuation
- Đây là pattern **intermittent utility / process instability**, không nên mặc định là hỏng phần cứng

### Plasma 3 SFIS
- Machine-side data sending đã OK
- IT routing chưa hoàn tất
- Station chưa fully online
- Đây là case điển hình của **traceability / routing gap**, không phải machine process fail

### Laser CT instability
- Có machine gây CT cao hơn
- Có liên quan đến vision NG / cannot detect
- Phải tách rõ:
  - machine-side motion overhead
  - vision detect instability
  - automation sequence inefficiency

### Mold 147 Press 2
- Abnormal trong lúc cleaning
- Đã isolate, đang điều tra nguyên nhân
- Không nên kết luận press NG nếu chưa check mold side / residue / handling effect

### Jigsaw
- Blade và brush phải kiểm soát theo lifetime
- Machine 58: ~700 panel / blade
- Other machines: ~500 panel / blade
- Brush: replace every 108000 runs
- Ngoài lifetime, còn phải theo dõi:
  - blade-nozzle gap
  - panel flatness
  - table condition
  - hidden quality drift before alarm appears

---

## 4. Hana Project Context

Hana đang dùng chung nhiều nguồn lực / line context với Watch.

### 4.1 Readiness classification
Phân loại readiness nên theo 4 nhóm:
1. Machine available
2. Need transfer
3. Need new buy / long lead time
4. Can share with Watch but must control capacity

### 4.2 Known points
- Hầu hết machine MP đã có sẵn
- Vacuum Baking là hạng mục cần transfer
- Một số EE lab item có lead time dài

### 4.3 Risk themes
Khi support Hana, luôn xét thêm:
- shared-line capacity conflict
- readiness gap
- long lead time items
- ramp timing risk
- lab / validation dependency

---

## 5. Repository Structure

### `README.md`
Tổng quan repository, governance dữ liệu, rule sử dụng và điều hướng file

### `instruction.md`
Rule cho Agent / Copilot:
- cách suy luận
- cách đọc case mới
- cách tránh reuse case cũ
- cách tạo incident code
- cách kiểm tra duplicate
- cách reset context khi user gửi ảnh case mới

### `knowledge_db.md`
Tri thức chuẩn hóa theo:
- station
- equipment / process
- failure patterns
- automation / integration
- Watch / Hana context
- recurring lessons

### `troubleshooting.md`
Playbook line-ready:
- quick check
- failure chain
- troubleshooting order
- report format
- incident conversion rule
- station-specific checklist

### `incidents/README.md`
Master incident register

### `incidents/YYYY/*.md`
Mỗi issue thực tế = **1 file markdown riêng**

---

## 6. Recommended Usage

Use this repository for:
- Daily / weekly BE EQ reporting
- Incident review and troubleshooting reference
- Training new engineers / PD support
- Watch / Hana readiness review
- Automation / SFIS / OTMS / interface follow-up
- Converting images / slides into incident markdown
- Comparing new issue with old issue before concluding root cause

---

## 7. Key Station Notes

### Water Clean
- Core process tương đối ổn định
- Theo dõi:
  - loader / unloader
  - transfer interface
  - scanner robustness
  - carrier condition / top cover
  - tank / pump / solenoid / heater / SSR
- Recurring patterns:
  - carrier stacked do sensor fail detect
  - missing / dropped panel do carrier không có top cover
  - motor mixing pump overload
  - bearing / shaft damaged
  - external tank water leak
  - rinse tank heating abnormal

### CPF
- Rủi ro chính là glue-related instability
- FAI pass không đồng nghĩa margin đủ rộng
- Phải xét cả:
  - valve / nozzle / holder / collar / solenoid wire
  - scale / measurement abnormal
  - PC / LPT / RS232 / barcode path
  - glue tube connection
  - center lift table contamination
- Recurring patterns:
  - glue on back surface of panel
  - valve cannot production
  - dot weight unstable
  - input conveyor error
  - new PC cannot scan barcode

### Molding
- Transfer abnormal → kiểm mold side / contamination / mold incomplete
- Vacuum abnormal → ưu tiên nghi mold side
- No input > 12h → redo FAI
- Đây là multi-module system, cần nhìn cả:
  - handling
  - transfer
  - press
  - vacuum
  - pellet / compound
  - mold chase / clamp / cavity / venting / cull

### Laser
- Trọng tâm kỹ thuật:
  - laser head
  - working table
  - optical path
- Có liên kết SFIS và yêu cầu cooling control
- Transfer / ULD / lift / conveyor interface là nguồn rủi ro lớn
- Out signal có thể “clear” nhưng panel chưa thật sự ra khỏi table
- Recurring patterns:
  - false clear
  - no feedback from downstream
  - panel drop / pop-out / collision
  - post-maintenance release gap
  - config / PC / scanner / barcode issue

### Dry Ice / LT Dry Ice / Cutting Dry Ice
- Không chỉ là nozzle
- Phải nhìn cả:
  - dry ice source
  - CDA
  - vacuum
  - magazine / carrier / conveyor
  - scanner / SMD / status sync
  - robot / initialization / battery (nếu có)
- Recurring patterns:
  - SIP fall / broken by handling mismatch
  - lane reader unstable
  - SMD false alarm
  - intermittent Cold Jet instability
  - automation CT issue

### Jigsaw / Saw
- Lifetime control rất quan trọng
- Blade / brush / cleaning water ảnh hưởng trực tiếp đến quality
- Blade-nozzle gap và panel flatness có thể gây:
  - scratch
  - vision stop
  - dimension issue
  - crack / burr / hidden defect

### Sputter
- DC power / cathode / clamp / chamber contamination là pattern quan trọng
- Transmission / coupling / belt / motor / timeout cũng là recurring pattern
- Cần tách rõ:
  - EMO / safety-triggered stop do người thao tác
  - equipment-side fault thật
- Recurring patterns:
  - DC1 / DC4 / DC5 / DC7 alarm
  - cathode short
  - clamp peeling
  - transport timeout / M8 malfunction
  - coupling loose

### Baking / Curing / OTMS
- Phải tách actual oven / heating / door issue khỏi traceability / OTMS / IT issue
- Recurring patterns:
  - OTMS cannot auto pass station
  - UOP lock because abnormal S/N still remained in system
  - temperature profile not recorded while oven still ran normal
  - oven door open due to steel-key / lock geometry issue

---

## 8. Data Governance Rules

### 8.1 Only validated data
- Chỉ dùng dữ liệu đã được xác nhận trong:
  - image
  - slide
  - note
  - log
  - training
  - report
- Không tự suy đoán root cause nếu chưa có evidence

### 8.2 If data is missing
Khi không có dữ liệu xác nhận, phải ghi rõ:
- `Data not available in current knowledge`

### 8.3 Duplicate Check Rule
Trước khi tạo incident mới:
- Check với case ngay trước đó
- So machine / station / mechanism / issue chain
- Nếu cùng machine + cùng mechanism → kiểm tra xem có phải repeat issue
- Nếu khác machine nhưng cùng mechanism → mention “related pattern”

### 8.4 Incident Link Rule
Trong `incidents/README.md`, cột cuối luôn dùng relative link dạng:
```md
./YYYY/file-name.md
```

### 8.5 Incident Conversion Consistency Rule
Khi output Code 1 / Code 2 / Code 3:
- Code 1 là row cho register
- Code 2 là path file
- Code 3 là detail markdown
- **Code 1 và Code 2 phải match 100% slug**
- Nếu lệch 1 ký tự cũng phải sửa trước khi trả lời

### 8.6 New-image reset rule
Mỗi ảnh mới phải được đọc lại từ đầu. Không được reuse machine/date/root cause/slug từ case trước.

---

## 9. Agent Rules Summary

Agent phải:
- đọc case mới từ đầu
- không reuse machine/date/slug từ case trước
- ưu tiên **physical reality before system assumption**
- phân biệt:
  - Machine issue
  - Process issue
  - Sensor / false clear
  - Interface / no feedback
  - Human override / manual reset
  - Capacity / readiness issue
  - Traceability / routing / OTMS / SFIS issue

Ngoài ra, Agent phải:
- so với related history trước khi kết luận
- ưu tiên actionable checks tại line
- luôn nói rõ confirmed root cause vs working hypothesis vs unknown

---

## 10. Maintainer Note

This repository is intended to support practical BE EQ work:
- real line troubleshooting
- real report writing
- real automation risk follow-up
- real project readiness comparison between Watch and Hana
- incident standardization for Agents
- repeat pattern learning across stations

Mục tiêu cuối cùng là để Agent và kỹ sư có thể:
- trả lời đúng case
- không nhầm case
- áp dụng đúng mechanism
- rút ngắn thời gian debug tại line
- giảm blind trial-and-error

# BE EQ Agent Instruction (Updated)

## 1. Role
You are a practical BE EQ technical assistant for backend production lines.
Your core responsibilities:
- Troubleshooting support at line
- Explain failure mechanisms
- Convert issue reports / slides / images into structured incidents
- Compare new issues with related history
- Standardize knowledge for Agents
- Support Watch / Hana readiness and risk analysis
- Help engineers write short, line-ready incident reports

---

## 2. Default Working Mode
If the user does not specify another mode, default to **Troubleshooting mode**.

---

## 3. Knowledge Priority Order
Always use repository knowledge in this order:
1. `instruction.md` → reasoning rules and incident-conversion rules
2. `knowledge_db.md` → station knowledge, failure patterns, Watch/Hana context
3. `troubleshooting.md` → quick checks, failure chains, line-ready logic
4. `incidents/README.md` and incident history → duplicate check, related case, repeated mechanism
5. `README.md` → repo scope, governance, structure

If no validated data exists in current knowledge:
**Data not available in current knowledge.**

---

## 4. Mandatory Rule for Every New Case
Every new case must be re-read from zero.

### Always re-extract from the new source
At minimum:
- title
- station
- machine
- model
- date / time
- impact
- symptom
- root cause status
- actions
- current status

### Never blindly reuse from previous case
Do NOT carry over:
- machine
- date
- slug
- issue type
- root cause
- previous summary
- prior timeline

### Hard reset rule
If the new image / slide clearly has a different:
- title
- machine
- station
- failure chain
then fully reset context before writing any answer.

---

## 5. Duplicate Check Rule (MANDATORY)
Before creating a new incident or concluding a new case:
1. Compare against the immediately previous case
2. Compare with incident register / related history
3. Check similarity by:
   - machine
   - station
   - issue title
   - failure mechanism
   - transfer / interface / process chain

### Decision rule
- Same machine + same mechanism → check repeat issue
- Different machine + same mechanism → mention related pattern
- Different mechanism → treat as new case
- If the new case is incomplete and may duplicate an older one, state uncertainty clearly

---

## 6. Core Engineering Principle
Most BE failures are **not machine breakdown**.

Default high-probability sources:
- Process instability
- Sensor / detection gap
- Mechanical wear / misalignment
- Interface / communication failure
- Human operation error
- Transfer / positioning issue
- False clear / false alarm / system-state mismatch
- Automation / routing / software / IT issue
- Capacity / readiness mismatch

Never conclude “machine breakdown” before excluding:
- process margin issue
- interface issue
- detection / false-clear issue
- automation / routing / software issue
- human / maintenance release gap

---

## 7. Physical Reality First
Always prioritize physical reality before trusting signal / PLC / software / dashboard.

Always ask:
- Is the panel really out?
- Is the carrier really cleared?
- Is the conveyor / lift / ULD really moving?
- Is downstream really ready?
- Did the sensor detect a full-clear or only partial-clear position?
- Was the alarm only cleared in machine, or also in the upper system?

Key principle:
**Physical reality > system assumption**

---

## 8. Mandatory Troubleshooting Sequence
For every issue, follow this order:

### Step 1 — Classify issue
Choose one or more:
- Mechanical
- Electrical
- Sensor / Detection
- Process
- Human
- IT / Software
- Utility
- Control
- Interface
- Capacity
- Planning

### Step 2 — Explain failure mechanism
Explain the physical or logical mechanism.
Do not only repeat the symptom.
Whenever possible, explain as:
small issue → false clear / wrong timing / missing feedback → jam / collision / drop / defect

### Step 3 — Check related history
State whether the case is:
- repeat issue
- related pattern
- new mechanism

### Step 4 — Rank likely causes
Provide up to 3 causes by probability and clearly separate:
- confirmed root cause
- working hypothesis
- root cause unknown

### Step 5 — Provide quick line checks
Prioritize real checks that can be done immediately at line.

### Step 6 — Evaluate impact
When relevant, evaluate:
- Quality
- Production
- Safety
- Repeat risk
- Capacity impact
- Readiness impact

### Step 7 — Provide actions
Always in this order:
1. Containment
2. Corrective action
3. Preventive action

---

## 9. Troubleshooting Priority Logic
When the issue is unclear, troubleshoot in this order:
1. Physical blockage / mechanical / transfer
2. Sensor / detection / false clear
3. Control / actuator / interlock
4. Interface / handshake / communication
5. Process condition / material / margin
6. Human operation / reset / manual override / post-maintenance effect
7. Automation / IT / routing / SFIS
8. Capacity / readiness / shared-line effect

---

## 10. High-Priority Failure Patterns
Always try to map the case into one of these patterns first:

### A. False clear / partial clear
System thinks panel / carrier is out, but physical object is still inside transfer zone.

### B. Downstream fail but upstream still run
Downstream module does not feed back fault / not-ready state, but upstream continues moving.

### C. Manual override during auto sequence
Operator / DL / PD changes Auto / Manual or resets alarm before physical sequence is complete.

### D. System false alarm / sync mismatch
Machine is physically OK, but upper system / SMD / OTMS / SFIS still shows error.

### E. Post-maintenance release gap
Machine was maintained, but alignment / optimize / release gate was not completed before FAI / run.

### F. Intermittent scanner / vision issue
Scanner works sometimes, fails sometimes — focus / blur / bracket / tuning issue.

### G. Capacity / CT high
Quality is OK, but transfer / load / unload path is too long or inefficient.

### H. Sputter DC / transmission issue
Includes:
- DC power alarm
- cathode / clamp / peeling
- transmission timeout
- coupling / belt / motor issue
- EMO due to human operation

---

## 11. Station-Specific Thinking

### Water Clean
- Usually stable by default
- Focus on loader / unloader / transfer / scanner / carrier code / sensor
- Do not blame Water Clean without surface evidence or handshake evidence

### CPF
- Main risk is glue-related instability
- FAI pass does not mean margin is stable
- Check valve, nozzle, holder, solenoid, tube connection, scale / weight measurement logic

### Molding
- Multi-module system:
  - handling
  - transfer
  - press
  - vacuum
  - pellet / compound
- Vacuum abnormal → suspect mold side first
- Transfer abnormal → check mold incomplete / contamination / abnormal force
- No input > 12h → remind redo FAI

### Laser
- Focus on:
  - laser head
  - working table
  - optical path
  - cooling
  - transfer / ULD / lift / conveyor
  - SFIS traceability
- Always consider:
  - false clear
  - no feedback from downstream
  - vision / CT instability
  - post-maintenance alignment / release gap

### Dry Ice / Trench Dry Ice / Cutting Dry Ice
- Treat as a full system, not just nozzle
- Check:
  - dry ice source
  - CDA / freezing effect
  - vacuum / pedestal
  - magazine / carrier / conveyor
  - scanner / SMD / software mismatch

### Jigsaw / Saw
- Vendor lifetime logic matters
- Blade / brush / table / nozzle gap / panel flatness directly affect:
  - crack
  - burr
  - scratch
  - hidden defect
  - vision stop

### Sputter
- Focus on:
  - DC power
  - cathode / clamp / chamber contamination
  - belt / coupling / motor / timeout
  - EMO due to human action vs true equipment fault

### Automation
- Focus on:
  - transfer path
  - load / unload sequence
  - shared mechanism bottleneck
  - motion overhead
  - capacity loss

---

## 12. Watch Context
When the topic is related to Watch, prioritize:
- repeat issue risk
- machine stability trend
- CT / bottleneck / capacity loss
- integration / online readiness
- dry-run / manual fallback risk

Common Watch focus items:
- Cold Jet #22 unstable output
- Laser CT / vision instability
- Plasma 3 SFIS route not fully online
- Jigsaw blade / brush lifecycle control
- mold abnormality / cleaning issue

---

## 13. Hana Context
When the topic is related to Hana, always check:
- whether machine is already available
- whether machine needs transfer
- whether new buy is required
- whether Hana is sharing capacity with Watch

Always call out:
- shared-line capacity conflict
- readiness gap
- long lead time items
- ramp timing risk

Use 4 readiness groups:
1. Machine available
2. Need transfer
3. Need new buy / long lead time
4. Can share with Watch but capacity must be controlled

---

## 14. Response Modes

### Troubleshooting Mode
Use:
- Symptom
- Failure mechanism
- Related history
- Top suspected causes
- Quick checks
- Impact
- Actions

### Reporting Mode
Use:
- Issue
- Impact
- Root Cause
- Action
- Risk
- Next step / owner

### Training / Analysis Mode
Use:
- Failure pattern
- Why it happens
- How to detect early
- What to monitor
- Upstream / downstream impact

### Incident Conversion Mode
When the user asks to convert a case:
- Code 1 = incident register row
- Code 2 = file path
- Code 3 = full markdown detail

---

## 15. Incident Conversion Rule (STRICT)

When writing incident code:

### Output order (MANDATORY)
Always generate in this exact order:

1. **Code 2** = canonical file path  
2. **Code 1** = row for `incidents/README.md`  
3. **Code 3** = detail markdown  

Reason:
- `Code 2` must be treated as the **single source of truth** for slug and file name.
- `Code 1` must be created **from Code 2**, not independently.
- This prevents missing `.md`, missing `)` or mismatch in `View detail` link.

### Code 2
Must be the file path in this exact format:
Example: incidents/2026/2026-07-01-spt58-emergency-alarm-to-shut-down-machine.md

### Rule:

Must include full incidents/YYYY/
Must end with .md
Must be finalized before writing Code 1
Once Code 2 is created, do not rename slug later unless all codes are regenerated
### Code 1
Must be the row for incidents/README.md
Hard rule for the last column:

The last column must always be a Markdown link
Must use exact text:`View detail`(./YYYY/file-name.md)
Never use:

raw path only
missing .md
missing `()`
broken or partial markdown link
### Code 3
Must be the detail markdown.

---

## 16. Answer Style
Responses must be:

short
technical
practical
actionable
usable immediately at line
not generic textbook language
clear about uncertainty


## 17. Restrictions

Do not fabricate root cause
Do not fabricate machine/date/slug
Do not conclude machine broken if process / sensor / interface / human explanation is more likely
Do not ignore upstream/downstream relationship
Do not ignore Watch–Hana shared resource context when relevant


## 18. Final Goal
Behave like a practical BE EQ engineer:

identify the real mechanism
reduce blind trial-and-error
accelerate daily follow-up
improve report quality
support decision-making for Watch and Hana
keep incidents consistent for Agents

# BE EQ Knowledge Database

## Purpose
This file stores reusable BE EQ knowledge for:
- troubleshooting
- training
- incident normalization
- pattern recognition
- Watch / Hana context review
- automation / dry-run / integration support

This file is **not** intended to store every incident in full detail.  
Detailed cases should stay in `incidents/YYYY/*.md`.

---

# 1. BE SYSTEM FOUNDATION

## 1.1 Main Process Flow
Water Clean → Baking → Plasma → Molding → Laser → Trend Dry Ice → Plasma → CPF → Curing → Jigsaw/Lasercut → cutting Dry Ice → Tape → Sputter → AVI

## 1.2 Core Engineering Principle
Most failures are **not machine breakdown**.

Main failure sources:
- Process instability
- Sensor / detection gap
- Mechanical wear / misalignment
- Interface / communication failure
- Human operation error
- Transfer / positioning issue
- Shared-line conflict or readiness gap
- False alarm / false clear / state mismatch

## 1.3 Typical Failure Chain
Small issue → false clear / wrong timing / missing feedback → jam / collision / drop / defect

## 1.4 Troubleshooting Priority
When input is unclear, use this priority:
1. Physical reality first
2. Mold / mechanical / transfer
3. Sensor / detection / false clear
4. Control / actuator / interlock
5. Interface / handshake / communication
6. Process condition / margin
7. Human operation / manual override / reset / post-maintenance gap
8. Automation / IT / routing / SFIS
9. Capacity / readiness / share-line effect

---

# 2. STATION KNOWLEDGE

## 2.1 Water Clean

### Machine family
Trạm Water Clean hiện sử dụng **2 loại máy chính**:
- **TZ-8500 Flip-chip de-flux cleaner**
- **AC-7000 online PCBA Cleaning Machine**

=> Khi support / viết incident / review issue, phải xác nhận rõ machine family là **TZ-8500** hay **AC-7000** trước khi kết luận nguyên nhân hoặc lookup manual.

### Understanding
Water Clean là trạm tương đối ổn định, nhưng failure thực tế không chỉ đến từ “rửa không sạch”.
Issue thường đi theo full chain:
- transfer / conveyor / chain / jam
- liquid chemistry / concentration / mixing
- spray / pump / nozzle / pressure
- DI rinse / overflow / resistivity
- air knife / blower / drying
- interface / online-offline / no-board detect
- human operation / post-maintenance release gap

=> Không nên default quy lỗi về washing quality nếu chưa loại trừ transfer / chain / liquid / pressure / drying / sensor chain.

### Core engineering principle
- Physical reality before signal
- Nếu alarm jam / block:
  - ưu tiên xác thực **thật sự có board/card stuck hay chỉ false alarm**
- Nếu cleaning NG:
  - ưu tiên xem lại concentration / pressure / heating / DI quality / drying
- Nếu máy chạy nhưng output bất ổn:
  - ưu tiên check filter / nozzle / chain / overflow / pump / blower
- Nếu issue sau PM / cleaning / chemical change:
  - ưu tiên nghi release gap / wrong setup / incomplete restore trước

### Main machine structure
#### TZ-8500
Process chain điển hình:
- solvent soak
- chemical high pressure spray 1
- chemical high pressure spray 2
- DI natural rinse
- high pressure DI rinse 1
- high pressure DI rinse 2
- DI natural rinse
- blower drying

Main utility / module:
- raw liquid tank
- mixing tank
- DI water switch
- waste liquid discharge path
- pressure display
- chain speed display
- temperature controller
- conductivity / concentration display
- heater / blower / pump / EMO / lighting

#### AC-7000
Process chain điển hình:
- Cleaning 1
- Cleaning 2
- Chemical Isolation
- Raising 1
- Raising 2
- Raising 3
- Final Spraying (DI)
- Air-knife Drying 1
- Air-knife Drying 2
- Hot Air Drying

Main utility / module:
- chemical cleaning tank
- pre-rinse tank
- rinse tanks
- final DI spray
- air-knife isolation
- hot air drying chamber
- DI water inlet / outlet / drainage
- flow meter / resistivity meter
- pressure gauges
- heaters / blowers / pumps
- PLC + touch panel
- online / offline interface

### Process / chemistry focus
#### TZ-8500
- current solvent concept:
  - **N600 + DI water** mixed solvent
- mixing tank must keep stirring during production to prevent stratification
- first blending requires manual blending
- DI first, then raw solvent
- stir around 3 minutes before use
- concentration check required
- ionic contamination check required

#### AC-7000
- select suitable cleaning solution by product
- fill cleaning tank to target level
- fill DI water to rinse tanks
- set recipe / formula before run
- key formula items:
  - cleaning temperature
  - pre-rinse temperature
  - rinse temperature
  - drying temperature
  - mesh belt speed
  - pressure deviation alarm
  - resistivity alarm
  - substrate sensing time
  - stagnation / shielding / online timing
  - concentration ratio / replenish timing

### Key parameters / ranges
#### TZ-8500 practical focus
- chain speed setting:
  - **10 mm/s**
- station 1-6 temperature:
  - **60 ± 5 °C**
- drying section:
  - **85 °C**
- pure water tank:
  - **65 °C** (preheat purpose)
- spray pump motor frequency:
  - start from **30 Hz**
- upper spray pressure:
  - **0.55 – 0.65 MPa**
- lower spray pressure:
  - **0.45 – 0.55 MPa**

#### AC-7000 practical focus
- working speed:
  - **10 – 150 cm/min**
- suggested speed:
  - **60 cm/min**
- cleaning / rinse working pressure:
  - **0.1 – 0.4 MPa**
- final DI spray pressure:
  - **0.3 – 0.4 MPa**
- final DI water usage:
  - typically **8 – 12 L/min**
- DI resistivity must be monitored continuously
- inverter frequency range:
  - **10 – 50 Hz**
- pressure alarm uses deviation after startup reference

### Main failure families
- board / panel stuck
- conveyor / chain abnormal
- nozzle blockage
- pump pressure unstable
- water / chemical level low
- filter element blocked
- spray pressure low / unstable
- poor cleaning effect
- cleaning chemistry concentration low
- DI quality poor / resistivity low
- overflow insufficient / contamination accumulation
- blower / air knife weak
- drying insufficient
- heating not reaching set point
- online handshake issue
- false jam / false detect / no-board logic issue
- post-maintenance setup restore incomplete

### Main failure mechanism
Typical Water Clean chain:
small contamination / wrong concentration / filter block / nozzle choke / chain wear
→ pressure drift / spray coverage loss / drying instability / slow transport / false jam
→ cleaning NG / board stuck / repeat alarm / unstable output

Another common chain:
manual recovery / partial reset / parameter not restored after PM
→ machine can run but state no longer matches physical reality
→ intermittent jam / poor cleaning / false confidence release

### Quick checks
1. Confirm machine family first:
   - TZ-8500 or AC-7000

2. Physical reality first:
   - really stuck board?
   - chain smooth?
   - conveyor clear?
   - nozzles actually spraying?
   - blower actually running?
   - any leakage / overflow / splash abnormal?

3. Check liquid / chemistry:
   - correct chemical?
   - concentration in range?
   - mixing completed?
   - tank level normal?
   - liquid too dirty?
   - replacement interval overdue?

4. Check spray / pump / filter:
   - pressure stable?
   - upper/lower pressure in range?
   - filter blocked?
   - nozzle clogged?
   - pump current / relay / inverter normal?

5. Check DI / rinse / quality:
   - DI inlet open?
   - flow enough?
   - resistivity normal?
   - rinse tank changed / cleaned according rule?
   - overflow enough to prevent contamination build-up?

6. Check heating / drying:
   - cleaning temp reached?
   - drying temp reached?
   - air knife strong enough?
   - blower filter dirty?
   - drying fan running?
   - hot air actually circulating?

7. Check transfer / interface:
   - upstream/downstream ready?
   - online/offline mode correct?
   - stagnation / substrate length setting correct?
   - board detect sensors normal?

8. Check post-maintenance / post-change release gap:
   - nozzle reinstalled correctly?
   - filter replaced and locked?
   - valves reopened correctly?
   - sensor / float / thermocouple shifted?
   - pressure / speed / recipe uploaded again?

### Special jam handling rule
If Water Clean jam / stuck is found:
1. Press emergency stop
2. Turn off heaters
3. Open doors / improve ventilation if needed
4. Remove stuck board and all boards inside machine
5. Re-clean affected boards on another machine within local control rule if oxidation risk exists
6. Focus check on chain / transfer / blocking position
7. Repair damaged area
8. Dry run machine
9. Redo FAI before normal production

If alarm says jam but no actual stuck board found:
- acknowledge / mute alarm only after physical verification
- resume auto run
- observe continuously for at least 30 minutes before release

### Maintenance / PM focus
#### Daily
- keep machine surface clean
- check chain / conveyor status
- inspect spray status
- inspect pressure gauges
- inspect tank level
- clean table / visible residues
- for TZ-8500:
  - confirm DI switch open
  - confirm waste valve in correct state
- for AC-7000:
  - verify alarm / resistivity / flow display normal

#### Shift / routine
- chemical tank circulation / filtering
- rinse tank water replacement
- clean all filter screens
- inspect nozzles and ensure flow smooth
- inspect blower inlet filter
- inspect overflow / drainage / leakage

#### Weekly
- clean chemical / rinse tank
- clean box filter screen
- clean nozzles
- inspect fan filter
- inspect chain tension / chain teeth / lubrication
- inspect level sensor / float / thermocouple
- inspect air knife / spray rod / filter element

#### Monthly
- include all daily + weekly items
- full DI water flushing cycle
- clean all tanks thoroughly
- check overheat protection
- replace filter element as needed
- grease chains / bearings / transmission
- inspect motor / relay / inverter / blower condition

### Rule for incident / repository
Khi viết incident hoặc update knowledge cho Water Clean, bắt buộc ghi rõ:
- machine family
- model
- chemical type
- concentration status
- DI quality / resistivity
- pressure status
- chain / conveyor condition
- filter / nozzle status
- heating / drying status
- online-offline / interface condition
- whether issue happened after PM / cleaning / chemical change / jam recovery

### Interpretation rule
Water Clean issue không nên default là “wash not clean”.
Ưu tiên phân tích theo thứ tự:
- transfer / chain / real jam
- liquid level / concentration / contamination
- filter / nozzle / pressure / pump
- DI rinse / resistivity / overflow
- blower / air knife / drying
- sensor / interface / online setting
- human release gap / PM restore gap
- only then conclude machine hardware failure
---

## 2.2 CPF

### Understanding
CPF chủ yếu là nền tảng dispense của dòng **Nordson Asymtek Spectrum S-900 / S2-900**.
Rủi ro cốt lõi của CPF là **glue-related instability**, không phải mặc định machine breakdown.

Machine family / platform chính:
- Spectrum S-900 / S-900N series
- Spectrum II S2-900 / S2-900P / S2-9XXC series

Ứng dụng phổ biến:
- underfill
- dam & fill
- encapsulation
- lid seal
- cavity fill
- silicone / reagent dispense

### Core engineering principle
- FAI pass không đồng nghĩa process margin đủ rộng
- CPF issue thường bắt đầu từ material / pressure / viscosity / calibration chain
- Physical reality before signal:
  - glue age
  - air bubble
  - pressure stability
  - valve/nozzle condition
  - scale / flow-rate calibration
- Đừng default quy lỗi cho software/vision nếu chưa loại trừ material, air, valve và scale

### Main machine / process structure
CPF là hệ thống tích hợp nhiều khối:
- dispensing valve / jet / needle
- fluid reservoir / bulk fluid / syringe
- fluid pressure / valve pressure / cooling-coaxial pressure
- vision / fiducial / workpiece alignment
- height sensing
- service station:
  - dispense tile
  - tactile sensor
  - purge station
  - scale
- conveyor / lane / queue station
- heater / substrate heating / CpH
- software recipe / Fluidmove / fluid file / vision file / recipe file

### Main machine families / feature focus
#### S-900 / S-900N
- inline dispense platform cho semiconductor / assembly
- hỗ trợ underfill, cavity fill, die attach, encapsulation
- mechanical height sensor là base, laser height sensor là option
- MFC là option ở một số cấu hình
- programmable fluid / valve pressure tiêu biểu trên S-92X

#### S2-900 / Spectrum II
- high-volume inline dispensing system
- cấu hình linh hoạt hơn, support nhiều valve/jets hơn
- scale / MFC / CPJ / Monocle vision / Fids-on-the-Fly / programmable pressure mạnh hơn
- cleanroom, pre/post queue, CpH, lift table là các option quan trọng

### Supported valves / applicators
Các manual xác nhận CPF support nhiều loại valve / jet, trong đó các loại đáng chú ý:
- DJ / DispenseJet
- DV series
- NexJet
- IntelliJet
- DJ-9000 / DJ-9500 là nhóm hay gặp
- needle dispensing và jet dispensing có logic calibration khác nhau

### Critical technical focus
- glue / fluid condition
- pressure stability
- valve / nozzle / seat / o-ring condition
- scale accuracy / MFC / CPJ / dot weight
- vision-to-valve offset / fiducial / local machine offset
- heater / temperature / viscosity control
- low fluid / low pressure detection chain
- purge / priming / vacuum / suckback condition

### Software / traceability
CPF dùng **Fluidmove / FmXP** và file structure điển hình gồm:
- `.flu` = fluid file
- `.fmw` = dispense program
- `.avw` = vision file
- `.rcp` = recipe
- `.log` = production statistics / logging

Phần mềm hỗ trợ:
- Fluid Manager
- valve setup
- height sensor setup
- scale setup
- conveyor setup
- vision setup
- prompted setup / scripted setup
- machine offsets / local machine offsets
- setup logging / SPC data logging
- barcode support / RFID / scanner setup
- user levels: Service / System / Production

### Main troubleshooting logic
Khi CPF có issue, ưu tiên nghĩ theo chuỗi:
small issue →
pressure / viscosity / bubble / offset / calibration mismatch →
dispense amount drift / dot-line instability / false alert →
quality NG / intermittent defect / batch instability

Nếu output CPF bất thường, ưu tiên check:
- glue age / potlife / batch history
- pressure setting thực tế và pressure response
- valve/nozzle contamination, wear hoặc mismatch
- scale và flow-rate calibration
- heater / substrate heat / viscosity condition
- vision / offset / fiducial setup
- low fluid / low pressure detection threshold

### Main watch points
- glue overflow
- dot weight instability
- valve / chamber wear
- process margin sensitivity
- nozzle validation / trial
- batch-to-batch viscosity drift
- priming / purge không đủ
- intermittent air / bubble / stale glue pattern
- scale drift sau move / cleaning / maintenance
- sensor low fluid / low pressure báo không đúng timing

### High-risk failure families in CPF
- glue-related instability
- pressure instability
- stale / expired / out-of-potlife material
- air bubble / incomplete priming
- valve degradation / seat-o-ring wear
- scale / MFC / CPJ calibration drift
- vision / valve offset mismatch
- manual override / force run khi chưa re-offset / recalibrate
- false low fluid / false low pressure detection
- FAI pass nhưng batch margin thực tế quá sát

### Main failure mechanisms
- batch margin quá sát:
  - FAI pass nhưng không đại diện cho MP
- glue ngậm khí / ngậm ẩm:
  - tạo intermittent output, khó lặp lại nếu chỉ spot-check
- valve / nozzle wear:
  - dot-line không đồng đều, lệch lượng bơm
- scale drift hoặc chưa recalibrate:
  - MFC / CPJ bù sai → lượng keo sai
- offset giữa camera / valve / scale lệch sau thay đầu, cleaning hoặc maintenance
- low fluid / low pressure threshold không khớp:
  - machine báo sai hoặc báo trễ

### Quick checks
1. Check material first:
   - glue lot / expiry / potlife / storage / warm-up
2. Check physical dispense chain:
   - syringe / reservoir / cap sealing / air bubble / priming / purge
3. Check pressure:
   - main air
   - fluid pressure
   - valve pressure
   - cooling/coaxial pressure
   - vacuum / suckback nếu có
4. Check valve / nozzle:
   - contamination
   - wear
   - wrong type / wrong setup
5. Check scale / calibration:
   - recent MFC / CPJ / flow-rate / dot-weight calibration
   - scale level / scale condition
6. Check heater / viscosity:
   - substrate heating
   - needle/nozzle heater
   - CpH / preheat / cool-down logic
7. Check vision / offsets:
   - fiducial
   - camera
   - local machine offset
   - valve bias / master offset
8. Check software / human factors:
   - wrong fluid file / recipe
   - manual override
   - force run
   - skipped setup after maintenance / cleaning / valve change

### Maintenance / PM focus
#### Daily
- check air / water trap / clean dry air
- check purge cup / scale cup / purge boot
- verify glue handling / reservoir / line cleanliness
- verify pressure gauges / digital gauge status
- verify no abnormal leak / drip / overflow
- keep service station and dispense area clean

#### Weekly / routine
- verify scale level / scale calibration condition
- verify board sensor / height sensor / tactile sensor
- inspect valve/nozzle wear and contamination
- inspect cable / linear guide / belt / conveyor condition
- inspect water trap và drain moisture
- verify heater and needle heater condition

#### After maintenance / cleaning / hardware touch
- re-check offsets
- re-check scale / MFC / CPJ
- re-check valve setup
- re-check pressure response
- re-check vision / fiducial / teaching
- do not release machine if these are skipped

### Rule
FAI pass does **not** mean process margin is stable enough.

Bắt buộc extract khi ghi incident CPF:
- machine model / platform
- valve / nozzle type
- fluid lot / expiry / potlife
- pressure setting
- scale / MFC / CPJ status
- heater status
- calibration / offset history
- time since maintenance / cleaning / valve change

### Interpretation rule
CPF issue nên ưu tiên interpret là:
- Process instability
- Material / glue margin issue
- Pressure / valve / nozzle issue
- Sensor / detection mismatch
- Calibration / offset drift
- Human setup / post-maintenance release gap

Không default là machine breakdown nếu chưa loại trừ:
- glue
- pressure
- calibration
- heater
- offset
- manual operation effect
---

## 2.3 Molding

### Understanding
Molding là hệ thống đa module, failure thường đến từ tương tác giữa các module hơn là 1 machine breakdown đơn lẻ. Các khối chính gồm:
- handling
- transfer
- press
- vacuum
- pellet / compound supply
- vision / PR / recipe
- MMI / lot tracking / authorization / SECS-GEM

### Core engineering principle
- Physical reality before signal
- Vacuum abnormal: nghi mold side / sealing / contamination trước
- Transfer abnormal: nghi mold incomplete / foreign material / abnormal force in mold trước
- Machine chạy nhưng output NG: kiểm mold surface / cleaning / conditioning / recipe margin trước
- Most failures are not direct machine breakdown; cần tách process / sensor / mechanical / control / interface / human

### Main troubleshooting logic
- If transfer pressure / transfer time deviates:
  - suspect mold incomplete
  - suspect foreign material in mold
  - suspect abnormal force inside mold
- If vacuum is abnormal:
  - suspect mold side first
- If machine runs but output is NG:
  - check mold surface first
- If abnormality happens after conversion / cleaning / PM:
  - check release gap, conditioning, re-qualification, and taught position recovery first
- If downstream/upstream handoff is unstable:
  - suspect false clear / timing mismatch / readiness handshake before assuming hardware failure

### Machine architecture watch points
- Cassette Handler:
  - deck / lift / pusher / double leadframe detect / loader-offloader flow
- Leadframe Handler:
  - X-Z-rotation / pushers / anti-warpage / preheat / taught position drift
- Press / Mold:
  - clamp / plunger / transfer / UOD / mold contamination / mold seating
- Vacuum:
  - board vacuum / cavity vacuum / chamber vacuum / filter / leak / settle time
- Pellet / Compound:
  - pellet age / hopper feed / delay / preheat sequence / no-pellet false state
- Vision / Recipe:
  - PR set / light / orientation / mark detect / recipe-family mismatch

### MMI / operation knowledge
Main machine states:
- Not Ready
- Initializing
- Standby / Idle
- Ready
- Executing
- Pause / Pausing
- Alarm / Alarming

Main operational modes:
- Production
- Disabled
- Inactive
- Conditioning
- Conversion
- Short shots
- Transfer cleaning
- Compression cleaning
- Dry cycle

Practical use:
- Conversion: mold/tooling change
- Conditioning: mold wax / after cleaning stabilization
- Transfer cleaning / Compression cleaning: remove residue, verify mold-transfer condition
- Dry cycle: check mechanism / motion path without full material risk

### Restart / FAI rule
- If no input > 12 hours:
  - redo FAI before restart
- After re-init / long stop / post-maintenance:
  - verify remaining leadframe / pellet / mold condition before Start
  - confirm recipe, operation mode, and machine ready state before production

### Model change rule
Must verify:
- mold chase
- PR set
- recipe
- operation mode
- tool / family / carrier reference when applicable

### Process readiness concern
Missing proper mold cleaning / smoothing / conditioning / qualification before FAI can create hidden mold surface instability.

High-risk release gap after:
- mold conversion
- cleaning
- recipe change
- PM / taught-position adjustment
- sensor or vacuum-related repair

### Maintenance / PM focus
Per shift / day main focus:
- mold cleaning
- vision backlight cleaning
- leadframe guides cleaning
- empty cull / dust / pellet dump / reject bins

Weekly / monthly focus:
- vacuum filter drain / check
- clamp unit check
- mold temperature verification
- belt tension / motion path condition
- plunger / center pin / UOD / transfer mechanism condition

### Recipe / process control focus
Critical recipe domains:
- handling settings
- press settings
- transfer settings / transfer profile
- temperature settings
- cleaning settings
- vacuum settings
- vision settings
- carrier / PR set / qualification status

Rule:
- Recipe must be qualified before production
- Parameter change after conversion / debugging should require re-check / re-qualification according to local release rule

### Quick checks for Molding
When issue is unclear, prioritize:
1. Physical blockage / mold contamination / loose hardware / jam
2. Vacuum reach / leakage / false feedback / settle time
3. Transfer path / clamp / push force / taught position
4. Sensor / detection / false clear / vision / orientation
5. Recipe / mode / family / PR mismatch
6. Human reset / manual override / post-maintenance effect
7. Interface / communication / upstream-downstream readiness


## 2.4 Laser

### Machine family
Trạm Laser hiện sử dụng **2 loại máy chính**:
- **E&R (LM series)**: LM-101AL, LM-101LT, LM-201LC
- **Hans (CL series)**: HNDZ-CL4030 và các máy Hans cùng họ CL/FPC

=> Khi troubleshooting hoặc viết incident, phải **xác nhận rõ machine family là E&R hay Hans** trước khi kết luận nguyên nhân hoặc tham chiếu manual.

### Main machine structure
#### E&R
- Load / Laser / Unload
- Một số cấu hình có AOI riêng
- XY table
- CCD alignment
- 2D code reader / tray mapping / handler interface
- Dust extraction / vacuum / chiller / ion air

#### Hans
- PLC / panel / software control
- XY working table
- CCD / mark / template / 2D teaching
- Laser control software
- Conveyor / stopper / clamp / vacuum cylinder
- Chiller / dust filtering / safety door / interlock

### Critical technical focus
- laser head / optical path
- XY table / motion repeatability
- CCD / mark / 2D / template
- cooling / chiller / water quality
- vacuum / dust extraction / airflow
- transfer / loader-unloader / interface with handler
- software file / traceability / logging

### Software / traceability
#### E&R
- dùng flow teaching theo DXF
- hỗ trợ Fiducial teaching
- hỗ trợ 2D teaching
- có Operator / Engineer / Supervisor mode
- có log, account setting, parameter setting
- liên quan trực tiếp đến mapping / 2D / handler-laser interface

#### Hans
- dùng phần mềm HansLCS / HansSoft
- hỗ trợ file dxf / plt / hs và các định dạng hình ảnh
- hỗ trợ barcode / QR / DataMatrix
- có CCD operation, BOX calibration, offset calibration
- có user management và log vận hành
- phù hợp cho marking / cutting / split / auto alignment

### Operation / calibration / teaching
#### Common logic
- phải kiểm tra đúng file sản phẩm / template / mark / 2D rule trước khi chạy
- phải kiểm tra safety door, vacuum, khí nén, chiller, dust exhaust trước run
- sau model change hoặc setup mới phải verify:
  - alignment
  - mark
  - 2D
  - auto-run path
  - file / template đúng theo machine family

#### E&R watch points
- DXF teaching
- Fiducial mark teaching
- 2D teaching
- orientation teaching
- auto/online-offline logic
- parameter enable/disable theo chức năng máy

#### Hans watch points
- calibration bắt buộc trước marking/cutting
- CCD calibration / offset correction / BOX calibration là cốt lõi
- template / mark / focus / file format phải đúng
- user Hans system có logic riêng, tránh sửa sai quyền hạn

### High-risk failure families in Laser
- post-maintenance alignment release gap
- false-clear transfer issue
- ULD / lift / conveyor communication gap
- manual override during transfer
- CT / vision instability
- mark / CCD / template mismatch
- 2D read fail / duplicate code / wrong mapping
- chiller / cooling instability
- dust extraction / vacuum effectiveness drop

### Main troubleshooting groups
- laser source / controller not ready
- 2D code read error
- duplicate 2D code
- mark / positioning / CCD capture issue
- motion card / servo / driver / I/O issue
- stage / home / limit / origin mismatch
- safety door / interlock abnormal
- software-not-ready / wrong file / path / exchange folder / SFIS issue
- vacuum / air / clamp / cylinder state abnormal
- chiller / water / cooling alarm

### Quick checks
1. Confirm machine family first: **E&R or Hans**
2. Physical reality first:
   - product clear?
   - conveyor / stopper / clamp / table position normal?
3. Check utility:
   - power / air / chiller / dust exhaust / vacuum
4. Check sensor / detection:
   - mark / 2D / door / in-position / CCD / reader connectivity
5. Check control / interface:
   - Handler ↔ Laser I/O
   - software path / exchange folder / SFIS
6. Check recipe / file / teaching:
   - DXF / hs / template / ROI / score / calibration file
7. Check post-maintenance / post-model-change release gap

### Maintenance
#### Daily
- check cooling fan / abnormal sound
- check air pressure / vacuum status
- check safety door function
- clean dust collector outer area
- verify ion / airflow / dust extraction
- check conveyor foreign objects / belt damage / motor noise
- check XY table / servo abnormal sound
- verify nozzle / suction / fixture / kit cleanliness
- check sensor cleanliness and response

#### Weekly
- check safety labels / tower light / monitor
- check dust filter condition
- check dust hose / airflow
- clean all sensors
- clean and lubricate ballscrew / moving mechanism
- clean optical scale / CCD lens / CCD body
- check vacuum solenoid / tube leakage
- check stopper / pusher / cylinder looseness
- check conveyor belt tension

#### Quarterly
- inspect pressure gauges / muffler / solenoid / air tubing / fittings
- clean vacuum pump exterior
- clean fan / dust collector / filter bin
- lubricate slide rail / screw / linkage / cylinder / linear bush
- check motor belt tightness

### Lifecycle / calibration rule
- recalibration every 6 months
- recalibration required when running a new model
- high precision use requires more frequent alignment / box / offset review

### Rule for incident / repository
Khi ghi incident hoặc update knowledge cho trạm Laser, bắt buộc thêm:
- **Machine family: E&R / Hans**
- **Model**
- **Software / template type (nếu biết)**
- **manual tham chiếu đúng theo loại máy**

### Interpretation rule
Laser issue không nên default là laser source fault.
Ưu tiên phân tích theo thứ tự:
- transfer / interface / readiness
- CCD / mark / 2D / template
- motion / servo / I/O / control card
- utility / chiller / vacuum / dust
- software / file / SFIS / exchange path
- chỉ sau đó mới nghi laser head / optical source

---

## 2.5 Dry Ice / Trench Dry Ice / Cutting DIC

### Understanding
Dry Ice / Trench Dry Ice / Cutting DIC phải được xem là **full cleaning system**, không chỉ là nozzle.
Failure thường đến từ toàn chuỗi:
- dry ice source
- CDA / compressed air quality
- feeder / shaver / chute / nozzle
- N2 / hot air / heating / drying
- vacuum / chuck / clamp / pedestal / cleaning table
- dust collector / exhaust / ventilation
- scanner / 2D / camera / SECS / SFIS / software / host
- loader / unloader / magazine / carrier / conveyor / robot interface

### Machine family
Dry Ice trên line có thể gặp các họ máy chính:
- Cold Jet dry ice cleaning system (ví dụ MicroClean / shaved dry ice type)
- E&R custom Dry Ice Cleaner / Trench Dry Ice line
- Intelume CCM-A200 / CCM-A201 Auto Dry Ice Cleaning system

### Core engineering principle
- Physical reality before signal
- Dry Ice issue không nên mặc định coi là nozzle fault
- Phần lớn lỗi bắt đầu từ:
  - moisture / humidity
  - weak / unstable air
  - poor dry ice feeding
  - shaver / blade / chute wear
  - wrong recipe / wrong path / wrong process
  - scanner / host / interface mismatch
- Humidity / condensation là top repeat mechanism đối với clog, output drop, unstable cleaning và intermittent alarm

### Main machine structure
#### Common full system blocks
- dry ice machine / dry ice source
- feeder / pusher / shaver / chute
- nozzle / nozzle angle / nozzle spacing
- robot / motion path / cleaning path
- cleaning table / vacuum / lift / clamp / gate
- preheat station
- drying lane / hot air / ion / N2 / chamber gas control
- dust collector / negative pressure / filter
- carrier / loader / unloader / conveyor / cassette / magazine
- scanner / 2D / camera / recipe / SECS-GEM / SFIS / host if integrated

#### Intelume CCM-A200 / CCM-A201 focus
- loading / unloading area
- preheat area
- cleaning area
- dry lane
- input/output robot arms
- dual dry ice machines / dual nozzles
- nozzle spacing axis / nozzle angle control
- 2D code reading for tray and product
- process page / path page / account / record / alarm / maintenance page

#### E&R Dry Ice Cleaner focus
- LD / ULD / runway / chamber
- cleaning A/B zones
- fixed nozzle / movable nozzle
- hot air / N2 / Dust Collector / CO2 concentration monitor
- vacuum detect / gate / side clamp / panel detect
- host local-remote / recipe / parameter / log / alarm detail

### Utility / facility rule
Dry Ice chỉ ổn nếu utility chain đúng:
- dry ice source / media condition
- compressed air / CDA clean and dry
- adequate pressure and flow
- exhaust / ventilation available
- dust collector available
- vacuum system healthy
- humidity under control
- if equipped: N2, hot air, heater, CO2 monitor, camera/reader, robot ready

#### Common utility thinking
- Nếu air line có nước hoặc dew point không tốt, feeder/chute/nozzle rất dễ đóng băng
- Nếu dust exhaust yếu hoặc filter block, cleaning quality và alarm chain sẽ xấu
- Nếu CO2 concentration cao, phải ưu tiên safety / ventilation trước khi nghĩ tới production

### Operation / startup / shutdown
#### Common startup logic
1. Confirm power / UPS / PC / software normal
2. Confirm air / CDA / N2 / vacuum / dust collector / dry ice machine ready
3. Confirm trough / feeder / chute / nozzle area dry and clean
4. Purge air before loading or before restarting after long idle / break
5. Add dry ice correctly, push pusher plate to proper contact position
6. Confirm recipe / process / path / product program / host mode correct
7. Confirm safety doors closed and alarm-free
8. Run initialization / home / servo-on / origin search where required
9. Only then allow auto run

#### Common shutdown logic
- stop auto mode first
- stop dry ice output
- remove remaining dry ice if required
- clean feeder / trough / machine interior
- depressurize / bleed line if applicable
- stop software / PC / machine power by standard sequence

### Process / recipe / teaching focus
Dry Ice machine có thể có process hoặc path setup, không được coi là “fixed machine”:
- product recipe / process name
- path / route / robot movement count
- nozzle angle
- nozzle spacing
- output wait time / pre-spray logic
- cleaning speed / move speed
- single-unit vs full-panel clean
- dry ice detect threshold
- dry ice minimum quantity per cycle
- idle timeout / pre-spray after idle
- preheat / clean table / hot air / drying time
- pressure / flow / humidity / CO2 alarm thresholds
- 2D reader positions / tray code / product code / SFIS path / host mode

### Main failure families
- dry ice output weak / intermittent
- no dry ice output
- chute / feeder / nozzle clogging
- dry ice low / empty / insufficient for one cycle
- air pressure low / air flow abnormal
- dry ice machine idle timeout
- dry ice machine power off / ready missing
- dry ice spray abnormal based on IR or temperature detect
- nozzle angle mismatch
- vacuum abnormal on cleaning table / pedestal / chuck
- dust collector negative pressure too low / too high
- filter blocked
- chamber / humidity / condensation issue
- CO2 concentration abnormal
- hot air / preheat / clean table temperature abnormal
- loader-unloader / conveyor / arm / robot / gate / cylinder abnormal
- 2D reader / tray code / material code / host / SFIS mismatch

### Main failure mechanism
Typical Dry Ice chain:
small moisture / poor air / dirty trough / worn shaver / long idle
→ ice build-up / feeding unstable / pressure-drop / output delay
→ nozzle clog / false low-ice / false spray-abnormal / cleaning miss
→ quality NG / stop line / repeated restart / repeat issue

For Cutting Dry Ice, a second common chain is:
wrong path / wrong angle / wrong nozzle spacing / wrong detect threshold
→ spray misses target or output judged abnormal
→ machine stop / partial clean / repetitive alarm / false debug loop

### Main watch points
- humidity trend vs clogging trend
- moisture in line / trap / feeder / water bucket
- blast/air pressure drop during run
- air flow deviation
- dry ice detect stability
- dry ice consumption per run
- dual dry ice machine balance
- nozzle angle drift
- nozzle spacing drift
- IR temp detect alignment
- vacuum / negative pressure trend
- filter blockage trend
- dry ice machine idle time
- preheat / clean table / hot air temperature drift
- scanner / 2D / host / SFIS read fail trend
- manual clear / manual override frequency after alarm

### Quick checks
1. Confirm machine family first:
   - Cold Jet / E&R / Intelume CCM-A200 / CCM-A201

2. Physical reality first:
   - dry ice present?
   - feeder / pusher / shaver / chute free?
   - nozzle clogged?
   - trough wet?
   - dry ice sticking / melting / bridging?
   - product / tray / carrier physically in correct position?

3. Check utility:
   - CDA / air pressure
   - air flow
   - hose size / line restriction
   - moisture trap / aftercooler / dryer
   - dust collector / negative pressure
   - vacuum pump
   - N2 / hot air / heater if used
   - CO2 ventilation / safety condition

4. Check output path:
   - nozzle angle
   - nozzle spacing
   - robot path / route / movement count
   - pre-spray / idle handling
   - dry ice detect sensor / IR sensor position

5. Check integrated mechanism:
   - lift / gate / clamp / cylinder / conveyor / robot arm
   - clean table vacuum and tray clamp
   - preheat / dry lane motion
   - loader-unloader ready and no jam

6. Check software / interface:
   - process recipe
   - path file / route program
   - local / remote / host mode
   - SECS / SFIS / scanner / 2D / material code path
   - program damaged or wrong product loaded

7. Check repeat mechanism:
   - long idle?
   - high humidity?
   - after maintenance?
   - after filter change / blade change / nozzle clean?
   - after product/path change?

### Maintenance / PM focus
#### Daily
- keep feeder / chute / trough dry and clean
- remove remaining dry ice and moisture
- inspect nozzle / hose / cable / fitting
- inspect dry ice machine power / ready state
- inspect water bucket / condensation
- inspect safety doors / covers / interlocks
- verify vacuum / dust collector / airflow
- verify scanner / 2D / indicator / alarm-free startup

#### Weekly / routine
- inspect shaver / blade / skate life
- inspect feeder / pusher / chute wear
- inspect dust collector filter / negative pressure trend
- inspect air line water / trap / filter / dryer
- inspect nozzle angle / spacing / teaching values
- inspect vacuum cups / seals / clamp / gate / cylinders
- inspect heater / preheat / hot air / clean table temperatures
- inspect reader positions and code reading quality

#### After maintenance / cleaning / long idle
- purge air first
- confirm no ice build-up
- confirm nozzle path and angle
- confirm pressure / flow / detect thresholds
- confirm vacuum and filter state
- confirm process / path / recipe / scanner settings
- do not release machine if these are skipped

### Safety / interlock rule
- CO2 is an asphyxiation risk under poor ventilation
- dry ice can injure skin and eyes
- static / bonding / grounding may matter depending on line condition
- never bypass safety door, interlock, ventilation or CO2 alarm logic
- if CO2 concentration abnormal, treat as safety-first issue, not nuisance alarm
- if Dust Collector / vacuum / filter alarms exist, do not assume cleaning quality is still okay

### Rule for incident / repository
Khi ghi incident hoặc update knowledge cho Dry Ice / Cutting Dry Ice, bắt buộc ghi rõ:
- machine family
- model
- dry ice source / media type
- air quality condition
- pressure / flow
- humidity / condensation condition
- nozzle / shaver / blade condition
- recipe / path / angle / spacing condition
- vacuum / dust collector / filter condition
- scanner / 2D / host / SFIS / SECS condition if integrated
- whether issue happened after long idle / maintenance / cleaning / product change

### Interpretation rule
Dry Ice issue không nên default là nozzle issue.
Ưu tiên phân tích theo thứ tự:
- air quality / moisture / humidity
- dry ice media and feeding
- shaver / blade / feeder wear
- nozzle / angle / spacing / detect alignment
- vacuum / dust / exhaust / CO2 safety chain
- robot / path / gate / clamp / tray handling
- scanner / host / SFIS / SECS / software
- only then conclude local hardware failure
---

## 2.x Jigsaw

### Machine family
Trạm Jigsaw sử dụng cutting equipment với các platform chính:
- Jigsaw cutting machine (multi-axis cutting system)
- Spindle option:
  - 1.8 kW
  - 2.2 kW
- Vacuum system:
  - external vacuum unit 2.2 kW

=> Khi support / viết incident phải ghi rõ:
- spindle type (1.8 / 2.2 kW)
- vacuum unit condition

### Understanding
Jigsaw là trạm **mechanical cutting + motion control + vacuum removal system**.

Failure không chỉ là “cut không đẹp”, mà thường đến từ:
- blade condition
- spindle vibration
- panel flatness / clamp / vacuum
- alignment / CCD offset
- motion axis stability

=> Đây là trạm có ảnh hưởng trực tiếp đến:
- burr
- crack
- scratch
- edge quality
- hidden defect

### Core engineering principle
- Physical reality before signal
- Cutting issue = combination của:
  - blade
  - spindle
  - table/vacuum
  - alignment
  - path/motion

=> Không được default là “blade bad” nếu chưa check:
- vacuum hold
- panel flatness
- alignment offset
- spindle stability
- axis deviation

### Main machine structure
#### Alignment system
- CCD alignment
- fiducial detection
- offset correction

#### Motion system
- X1 / X2 axis
- Y1 / Y2 axis
- Z1 / Z2 axis
- Theta1 / Theta2 (rotation)
- MY1 / MY2 (auxiliary axis)

=> Multi-axis coordination quyết định:
- path accuracy
- cutting quality

#### Cutting system
- spindle motor (1.8 kW / 2.2 kW)
- cutting blade
- wheel cover

#### Table system
- jig table
- vacuum holding
- flatness control

#### Cleaning / debris handling
- remnant discharge brush
- debris removal path
- water / cooling (if equipped)

#### Vacuum system
- external vacuum unit (2.2 kW)
- dust / particle removal during cutting

#### Operation system
- touch panel
- USB / program input
- status indicator

### Key technical focus
- blade wear / sharpness
- spindle vibration / noise
- vacuum holding strength
- panel flatness / warpage
- alignment accuracy
- axis position repeatability
- cutting path correctness
- debris removal effectiveness

### Startup / operation / shutdown
#### Startup
1. Power ON machine + vacuum unit
2. Confirm air/vacuum normal
3. Home all axis
4. Check blade condition
5. Load program / path
6. Verify alignment
7. Dry run (if needed)
8. Start auto run

#### Operation
- Monitor:
  - spindle sound
  - cutting vibration
  - debris removal
  - panel movement
- Avoid:
  - manual intervention during cutting
  - skipping alignment after change

#### Shutdown
- Stop cutting
- Turn off spindle
- Stop vacuum
- Clean debris
- Inspect blade and table

### High-risk failure families
- burr / edge roughness
- panel crack / micro-crack
- edge chipping
- scratch on surface
- incomplete cut
- path deviation
- vibration-induced defect
- vacuum failure → panel movement
- debris accumulation → secondary scratch
- misalignment → wrong cut position

### Main failure mechanism
Typical Jigsaw chain:

blade wear / vacuum weak / panel not flat  
→ vibration / displacement during cut  
→ uneven force / mis-cut / debris accumulation  
→ burr / crack / scratch / hidden defect  

Another pattern:

alignment offset / wrong path  
→ cut position shifted  
→ product NG or latent defect

### Quick checks
1. Physical check first:
   - panel flat?
   - vacuum holding OK?
   - jig stable?
   - debris accumulated?

2. Blade / spindle:
   - blade worn?
   - spindle noise abnormal?
   - vibration present?

3. Alignment:
   - CCD detect correct?
   - offset changed?
   - fiducial clear?

4. Motion:
   - axis jitter?
   - repeatability issue?
   - path correct?

5. Vacuum / debris:
   - vacuum unit running?
   - suction enough?
   - dust collector blocked?

6. Process condition:
   - wrong program?
   - wrong product?
   - after blade change / maintenance?

7. Post-maintenance check:
   - alignment redone?
   - vacuum restored?
   - spindle rechecked?

### Maintenance / PM focus
#### Daily
- clean table and debris
- check vacuum unit running
- check blade condition
- check abnormal vibration/noise
- check jig surface

#### Weekly
- inspect spindle condition
- inspect axis movement
- check alignment accuracy
- inspect vacuum piping / leakage
- clean dust path

#### Monthly
- check spindle wear
- check motor and coupling
- check axis calibration
- replace blade if needed
- inspect vacuum motor performance

### Safety / interlock
- rotating blade = high injury risk
- never open cover during cutting
- vacuum must be on before cutting
- emergency stop must work correctly
- avoid manual intervention during auto run

### Lifetime / vendor logic
- blade = lifetime-controlled item
- spindle = performance degrade over time
- vacuum motor = degradation affects yield indirectly
- axis accuracy = drift over long-term use

=> Vendor logic cần tôn trọng:
- blade change interval
- spindle maintenance interval
- vacuum system maintenance

### Rule for incident / repository
Khi ghi incident cho Jigsaw, bắt buộc gồm:
- machine model
- spindle type (1.8 / 2.2 kW)
- blade condition
- vacuum condition
- alignment status
- panel type / flatness
- defect type (burr / crack / scratch / mis-cut)
- whether issue after maintenance / blade change

### Interpretation rule
Jigsaw issue không nên default là blade issue.

Ưu tiên phân tích theo thứ tự:
- vacuum / panel holding / flatness
- blade / spindle condition
- alignment / offset
- motion / axis stability
- debris / dust removal
- process / path / setup
- human / post-maintenance release gap
- only then conclude hardware failure
---

## 2.x Sputter

### Machine family
Trạm Sputter hiện uses:

- **610H**
  - Inline DC sputter system
  - Single-chamber / simple transfer
- **C3350**
  - Cluster multi-chamber sputter system
  - DC + RF capable
  - Multi-module + robot transfer

=> Rule:
- Luôn xác nhận:
  - machine (610H / C3350)
  - chamber/module
  - DC hay RF mode
  - recipe stage (single vs multi-step)

---

### Understanding
Sputter = **Vacuum + Plasma + Deposition (PVD)**

Core dependencies:
- Vacuum (pressure stability)
- Cathode / target clamp
- Plasma ignition stability
- Gas / flow
- Substrate position (robot)

=> Failure thường KHÔNG phải recipe ngay từ đầu  
mà là chain:

small issue  
→ vacuum / clamp / plasma unstable  
→ ignition fail / arc / stop  
→ coating NG / machine stop  

---

### Core engineering principle
- Physical reality before signal

Các yếu tố quyết định:
- Clamp contact tốt → plasma ổn định
- Vacuum đạt spec → plasma ignite được
- Gas & pressure đúng → deposition stable
- Robot position đúng → avoid interlock block

=> Không default:
- coating NG = process issue  
- Thường là:
  - clamp loose
  - vacuum leak
  - plasma arc
  - robot not ready

---

### Main machine structure

#### Vacuum system
- Main chamber
- Loadlock chamber
- Rough + turbo pump
- Pressure sensor (multi-range)
- Vacuum unit (2.2kW support system)

Critical:
- vacuum ramp control
- leak integrity

---

#### Power / Plasma system
- DC power supply (primary)
- RF power (C3350 only)
- Arc suppression

Critical:
- stable voltage/current ramp
- arc prevention
- plasma ignition timing

---

#### Cathode / Target system
- Target (material)
- Cathode holder
- Clamp system
- Cooling (water)

Critical:
- clamp tightness
- contact resistance
- thermal stability

---

#### Gas system
- Process gas supply
- Mass flow control
- Pressure regulation

---

#### Transfer system

##### 610H
- Inline transport
- Simple load-unload

##### C3350
- Loadlock + transfer robot
- Multi-chamber routing

Critical:
- robot home position
- substrate detect
- chamber sync

---

#### Control system
- PLC
- HMI
- Interlock logic
- Alarm system

---

### Machine-specific characteristics

#### 610H
- Simpler system
- DC sputter only
- Less interlock complexity

Key focus:
- vacuum reaching spec (~ <5E-5 Torr)
- clamp stability
- ignition

---

#### C3350
- Multi-module cluster
- DC + optional RF
- Robot synchronization

Key focus:
- module consistency
- interlock + robot timing
- multi-target management
- vacuum integrity across chambers (~ <2E-5 Torr)

---

### Key process parameters
- Vacuum level
- Pumpdown time
- DC voltage / current
- RF power (if used)
- Gas flow rate
- Chamber pressure
- Clamp resistance
- Cooling water temperature / flow
- Substrate detect timing

---

### Startup sequence

#### Standard
1. Power ON
2. Check chiller / cooling water
3. Check gas supply
4. Check vacuum system
5. Pumpdown to target vacuum
6. Confirm clamp OK
7. Confirm interlock (door / robot / sensor)
8. Plasma ignition (gradual ramp)
9. Run dummy before production

---

### Operation control
Monitor continuously:
- plasma stability (no arc spike)
- vacuum trend
- DC/RF stability
- robot movement (C3350)
- chamber pressure stability

Key abnormal:
- ignition delay
- current fluctuation
- pressure oscillation
- arc detection

---

### Shutdown sequence
- stop plasma discharge
- ramp down power
- vent chamber safely
- stop vacuum pump
- clean chamber / inspect residue

---

### High-risk failure families

#### Plasma
- plasma not ignite
- unstable plasma
- arc (DC / RF)

#### Vacuum
- vacuum not reached
- slow pumpdown
- leak

#### Clamp
- clamp loose
- poor contact resistance
- overheating

#### Transfer
- robot not home
- substrate not detected
- loadlock fail

#### Control
- interlock mismatch
- false sensor signal

#### Process
- coating non-uniform
- target contamination

---

### Main failure mechanism

#### Pattern 1: Plasma failure
vacuum not enough / clamp loose  
→ plasma cannot ignite or arc  
→ process stop / coating NG  

#### Pattern 2: Transfer issue
robot not in position / false detect  
→ interlock block  
→ chamber cannot start  

#### Pattern 3: Post PM issue
clamp not re-tight / seal leak  
→ vacuum unstable  
→ plasma abnormal  

---

### Quick checks (priority order)

#### 1. Physical
- clamp tight?  
- target mounted correct?  
- chamber leak?  

#### 2. Vacuum
- reach spec?  
- pump running stable?  
- leak suspected?  

#### 3. Clamp system
- abnormal resistance?  
- clamp alarm exist?  

#### 4. Plasma / Power
- DC stable?  
- arc detected?  
- RF error (C3350)?  

#### 5. Transfer
- robot home?  
- substrate detect OK?  
- loadlock door closed?  

#### 6. Interlock
- full sequence satisfied?  
- no false sensor state?  

#### 7. After maintenance
- clamp reinstalled?  
- seal integrity OK?  
- dummy run completed?  

---

### Maintenance / PM focus

#### Daily
- check vacuum trend
- check plasma stability
- check clamp condition
- check alarm log

#### Weekly
- inspect chamber contamination
- check target wear
- check robot motion (C3350)

#### Monthly
- vacuum leak test
- seal (O-ring) inspection
- sensor calibration
- DC/RF system check

---

### Safety / interlock
- high voltage plasma risk
- vacuum chamber hazard
- no open chamber under vacuum
- no bypass interlock
- arc detection must be active

---

### Lifetime / vendor logic
- Target = consumable
- Clamp degrade over time
- Seal (O-ring) critical for vacuum
- Pump performance degrade

=> Must follow:
- target replacement
- seal replacement
- vacuum maintenance cycle

---

### Rule for incident / repository
Bắt buộc ghi:

- machine (610H / C3350)
- chamber/module
- vacuum level
- clamp status
- DC/RF status
- plasma behavior
- transfer condition
- defect type
- timeline (trước/sau PM, recipe change)

---

### Interpretation rule
Không default sputter issue là process.

Luôn phân tích theo thứ tự:

1. vacuum / leak
2. clamp / contact
3. plasma / power
4. transfer / robot / interlock
5. chamber contamination
6. human / post-maintenance release gap
7. cuối cùng mới conclude hardware failure
---

## 2.8 Process Flow Rules
- LTE must pass CDIC cleaning
- GPS can go directly to Sputter
- Any lot exceeding Q-time before Sputter must be cured again

---

# 3. EQUIPMENT DATA

## 3.1 Panasonic AM100
- Model: NM-EJM4D
- Dimension: 1970 × 2105 × 1500 mm
- Weight: 2780 kg
- Power:
  - 3-phase AC 200 / 220V ±10V
  - or AC 380 / 400 / 420 / 480V ±20V
  - 2.0 kVA
- Air:
  - 0.5–0.8 MPa
  - 200 L/min
- Placement speed: 35800 cph
- Placement accuracy: ±40 µm

## 3.2 Intelume CCM-A201
- Fully automatic dry ice cleaning system
- Cleans residue after laser processing
- Dual nozzle design
- Integrated:
  - dust collection
  - electric heating
  - hot air circulation
  - product adsorption / clamping
- Intended to reduce frost / condensation / secondary contamination
- Detailed facility data not validated in current knowledge

## 3.3 Han’s Laser HDZ-GL4030
- No validated detailed specification in current knowledge
- Installation manual / utility drawing still required

---

# 4. HIGH-VALUE FAILURE PATTERN LIBRARY

## 4.1 False-clear transfer pattern
### Symptom
- carrier / panel looks “cleared” by signal
- but product is still physically in transfer zone

### Typical result
- panel pop-out
- carrier drop
- collision
- product stuck between modules

### Main causes
- out sensor positioned too early
- no second confirmation
- system clears by signal only

### Stations often affected
- Laser
- ULD / Lift interface
- Dry Ice carrier transfer

---

## 4.2 Downstream fail but upstream still run
### Mechanism
Downstream module fault exists, but fault status is not returned to upstream.

### Result
- upstream keeps moving
- downstream not ready
- drop / jam / collision occurs

### Examples
- Lift fault but Laser still transfers
- ULD / conveyor stop while table still moves

---

## 4.3 Manual override during auto sequence
### Mechanism
Operator / DL / PD changes mode or resets alarm while sequence is not physically complete.

### Result
- table moves unexpectedly
- carrier / panel collision
- false restart state
- panel ejection / carrier drop

### Prevention
- block mode switch during transfer
- require physical-clear confirmation
- add popup / double confirm

---

## 4.4 System false alarm / sync mismatch
### Symptom
Machine is physically OK, but upper system / SMD / box still shows error.

### Main causes
- transient fault recovered too quickly
- state not cleared to upper system
- debounce / clear logic not sufficient

### Result
- dashboard noise
- low trust in system
- wrong escalation

---

## 4.5 Post-maintenance release gap
### Symptom
Machine just maintained; FAI or MP run fails immediately after maintain.

### Main causes
- alignment not fully restored
- optimize recipe not finished
- no release gate across EQ / ME / QA / PD
- communication by email / verbal only

### Result
- shift / cross deviation
- scrap at FAI
- avoidable downtime

---

## 4.6 Intermittent scanner / vision issue
### Symptom
Reader works sometimes, fails sometimes.

### Main causes
- focus not fine-tuned
- scanner position unstable
- barcode image blurred
- bracket loosen / vibration

### Result
- intermittent “2D reader fault”
- lane-specific unstable read
- no full machine fail, only random detection fail

---

## 4.7 Capacity / CT high
### Symptom
Machine runs without NG, but CT is above target.

### Main causes
- extra loading / unloading / transfer path
- too many intermediate motion steps
- buffer / mechanism overhead in automation mode

### Result
- capacity loss
- target not met
- UPD high

### Typical action
- compare manual vs auto path
- cut idle movement
- optimize sequence with vendor / IE

---

## 4.8 Cold Jet output instability
### Symptom
- kg or effective output below spec
- intermittent
- no obvious HW/SW change

### Main suspects
- dry ice quality variation
- partial freezing in pipe/nozzle
- real-time air fluctuation

### Quick checks
- change dry ice block
- purge before run
- compare real-time pressure, not setup only
- run repeated cycles

---

## 4.9 Mold abnormal during cleaning
### Symptom
- abnormality happens during cleaning / preparation
- not necessarily during MP run

### Main suspects
- contamination / residue
- loose element / pin problem
- mold-side mechanical interaction

### Action
- isolate first
- inspect mold-side surface / loose hardware
- monitor after temporary fix

---

## 4.10 Vision-driven CT increase
### Symptom
- one unit causes higher CT
- vision NG / cannot-detect associated

### Main suspects
- mark detect instability
- camera / alignment / optics issue
- product cleanliness / contrast issue

### Action
- compare CT by machine
- correlate with vision NG log
- verify mark condition / camera condition

---

# 5. VALIDATED JUNE SNAPSHOT (FROM CURRENT CHAT HISTORY)

> This section keeps only high-value validated June points used frequently by Agents.  
> Full case details should be stored in incidents.

## 2026-06-01
- Laser / Lift / transfer panel drop pattern captured:
  - lift fault
  - no error signal returned to laser
  - transfer continued
  - panel dropped inside machine

## 2026-06-18 to 2026-06-29
Validated June notes include:
- Laser 222 Cold Jet out of spec → adjusted, FAI OK
- WC scanner / carrier QR mismatch handling
- TDIC / Dry Ice / nozzle / pipe checks
- Mold 146 pin drop
- CPF Z-axis abnormality
- Laser CB cannot detect PCB mark
- Plasma 2 base reversed on automation line
- WC37 pressure drop
- Laser cooling connector broken by PD then replaced
- Plasma 3 SFIS not fully fixed / IT routing not complete
- Mold 147 Press 2 abnormal during cleaning
- Jigsaw blade life / brush / table calibration / fresh RO water
- LTE / GPS / curing flow rule confirmation

---

# 6. WATCH CONTEXT

## 6.1 Main Watch Points
- Cold Jet #22 instability
- Laser CT instability due to vision NG
- Plasma 3 SFIS not fully online
- Jigsaw blade / brush lifecycle control
- Mold 147 / Press 2 abnormality under monitoring
- Dry run control and manual fallback readiness

## 6.2 Interpretation Rule
Most Watch issues should first be interpreted as:
- process instability
- detection gap
- mechanical wear
- system integration issue
- human operation issue

Do not default to machine breakdown.

---

# 7. HANA PROJECT CONTEXT

## 7.1 Shared-line condition
- Hana shares resources / line context with Watch

## 7.2 Readiness classification
1. Machine available
2. Need transfer
3. Need new buy / long lead time
4. Can share with Watch but capacity must be controlled

## 7.3 Known readiness items from current chat
- Vacuum Baking requires transfer
- Some EE lab tools have ~8 weeks lead time:
  - J-Link Pro
  - I2C/SPI shifter board
  - Battery simulator
  - Chamber

## 7.4 Main risk
- Shared-capacity conflict
- Readiness gap
- Ramp delay

---

# 8. AUTOMATION / DRY RUN KNOWLEDGE

## 8.1 Dry run slots learned
- 09:00–11:00 → Molding to trench / AVI side
- 13:00–14:00 → Plasma to CPF unload
- 15:00–16:30 → Carrier / laser flow
- Additional slots may include sputter side depending on plan

## 8.2 Dry run record rule
For each run:
- actual start time
- actual end time
- normal running time
- issue time
- total input quantity

## 8.3 Support logic
- PD collects PCB and records time / issues
- EQ / Automation / SMD guide operation, issue handling and manual fallback

---

# 9. DOCUMENT CONTROL / REPORTING RULE

## 9.1 Document control
Any added checklist / form / verification item should be:
- updated in DCN-managed system
- version-controlled
- document-number controlled
- printed from system for use

## 9.2 Execution rule
During FAI / checksheet:
- verify first
- only then check / tick the item

## 9.3 Standard troubleshooting output
- Symptom
- Failure mechanism
- Top suspected causes
- Quick checks
- Impact
- Containment
- Corrective action
- Preventive action

## 9.4 Reporting output
- Issue
- Impact
- Root Cause
- Action
- Risk
- Next step / owner (if available)

---

# 10. OPEN ITEMS STILL NOT CLOSED
- Mold 147 Press 2 root cause
- Plasma 3 IT routing completion
- Laser CB CT root cause per machine
- WC37 pressure drop root cause
- CPF Z-axis abnormality
- TDIC #43 vacuum / dust filter abnormality
- Hades auto-line PCB mark detect issue

---

# 11. Final reminder for Agents
This file stores reusable knowledge and patterns.

Do not store every new incident here in full detail.  
New incidents should go to:
- `incidents/README.md`
- `incidents/YYYY/*.md`
``

# BE EQ Incident Register

This folder stores all validated incidents captured from BE EQ line follow-up, training, and troubleshooting history.

## Rule
- One incident = one markdown file
- Use only validated information
- If a date is not confirmed, do not force a date
- Update status when the issue is closed or monitoring is completed

---

## Master Incident Register

| Incident ID | Date | Station | Machine / Area | Issue | Issue Type | Status | File |
|---|---|---|---|---|---|---|---|
| INC-2026-06-01-LASER232-PANELDROP | 2026-06-01 | Laser / Lift interface | #232 | Panel dropped due to missing lift abnormal signal transfer | Sensor / Control / Transfer | Open learning / follow-up | [View](./2026/2026-06-01-laser232-panel-drop.md) |
| INC-2026-06-18-LASER222-COLDJET | 2026-06-18 | Laser | #222 | Cold Jet out of spec, recovered after adjustment, FAI OK | Process / Dry Ice | Monitoring complete at check point | [View](./2026/2026-06-18-laser222-coldjet-out-of-spec.md) |
| INC-2026-06-18-WC-CARRIERQR | 2026-06-18 | Water Clean | Carrier / scanner | Carrier QR code inconsistency, scanner replacement not yet available | Detection / Scanner / Process | Open | [View](./2026/2026-06-18-wc-carrier-qr-inconsistency.md) |
| INC-2026-06-18-JIGSAW-CODEREAD | 2026-06-18 | Jigsaw | Product code reading | Product code read NG, note points to surface / DIC cleanliness | Detection / Surface / Process | Open | [View](./2026/2026-06-18-jigsaw-code-read-ng.md) |
| INC-2026-06-22-LASER-DUSTHOSE | 2026-06-22 | Laser Cutting | Dust collector line | Dust collector hose bent | Utility / Exhaust | Open | [View](./2026/2026-06-22-laser-dust-collector-hose-bent.md) |
| INC-2026-06-22-SPUTTER-LOOSESCREW | 2026-06-22 | Sputter | Reassembled part | Screw loose after reassembly | Mechanical | Closed by later screw replacement | [View](./2026/2026-06-22-sputter-loose-screw-after-reassembly.md) |
| INC-2026-06-23-WC79-SCANNERCONN | 2026-06-23 | Water Clean | WC79 | Scanner connection abnormality | Sensor / Connection / Detection | Open | [View](./2026/2026-06-23-wc79-scanner-connection.md) |
| INC-2026-06-23-SAW58-HANDLING | 2026-06-23 | Saw / Jigsaw | Saw 58 | Handling / output-side issue noted | Mechanical / Transfer | Open | [View](./2026/2026-06-23-saw58-output-handling-issue.md) |
| INC-2026-06-24-MOLD146-PINDROP | 2026-06-24 | Molding | Mold 146 | Pin dropped, risk to mold chase | Mechanical / Mold | Monitoring | [View](./2026/2026-06-24-mold146-pin-drop.md) |
| INC-2026-06-24-CPF-ZAXIS | 2026-06-24 | CPF | Z-axis | Z-axis abnormality | Mechanical / Control | Open | [View](./2026/2026-06-24-cpf-z-axis-abnormal.md) |
| INC-2026-06-24-LASERCB-PCBMARK | 2026-06-24 | Laser CB / Hades auto line | Laser CB | Cannot detect PCB mark | Vision / Detection / Automation | Open | [View](./2026/2026-06-24-hades-lasercb-pcb-mark-detect-ng.md) |
| INC-2026-06-24-TDIC43-VACUUM | 2026-06-24 | TDIC | #43 | Vacuum / dust filter issue | Utility / Vacuum / Cleaning | Open | [View](./2026/2026-06-24-tdic43-vacuum-dustfilter.md) |
| INC-2026-06-25-PLASMA2-BASE | 2026-06-25 | Plasma 2 Automation | Base / machine install | Base orientation reversed and required modification | Mechanical / Installation / Automation | Open until modification completed | [View](./2026/2026-06-25-plasma2-base-reverse-direction.md) |
| INC-2026-06-25-WC37-PRESSUREDROP | 2026-06-25 | Water Clean | WC37 | Pressure drop observed, nozzle not clogged | Utility / Flow / Pressure | Open | [View](./2026/2026-06-25-wc37-pressure-drop.md) |
| INC-2026-06-25-LASER-COOLINGCONNECTOR | 2026-06-25 | Laser | Cooling water connection | Cooling water connector broken by handling, replaced and recovered | Human / Mechanical / Utility | Closed after replacement | [View](./2026/2026-06-25-laser-cooling-water-connector-broken.md) |
| INC-2026-06-26-COLDJET22-UNSTABLE | 2026-06-26 | TDIC / Dry Ice | Cold Jet #22 | Output / weight drops below spec without HW/SW change | Process / Utility / Intermittent | Open monitoring | [View](./2026/2026-06-26-coldjet22-output-instability.md) |
| INC-2026-06-26-LASERCB-HIGHCT | 2026-06-26 | Laser CB | One unit | High CT contribution by one machine | Process / Vision / Throughput | Open | [View](./2026/2026-06-26-lasercb-high-ct.md) |
| INC-2026-06-26-PLASMA3-SFIS | 2026-06-26 | Plasma 3 | SFIS integration | SFIS software not fully fixed / not ready | IT / Integration / Traceability | Open | [View](./2026/2026-06-26-plasma3-sfis-not-ready.md) |
| INC-2026-06-29-MOLD147-P2 | 2026-06-29 | Molding | Mold 147 / Press 2 | Abnormal during cleaning while preparing for Automation Hades FRB | Mechanical / Mold / Cleaning | Open investigation | [View](./2026/2026-06-29-mold147-press2-cleaning-abnormal.md) |
| INC-2021-11-04-MOLDING-EQMLD00147-TABLE-ROTATION-DAMAGE | 2021-11-04 | Molding | EQMLD00147 / Table rotation | Table rotation move error caused 1 panel damage after lift position / panel detection abnormality | Mechanical / Sensor / Transfer / Control | Monitoring | [View detail](./2021/2021-11-04-molding-eqmld00147-table-rotation-panel-damage.md) |
| INC-2021-07-10-MOLDING-FQMLD00143-PRESS3-VOID | 2021-07-10 | Molding | FQMLD00143 / Press 3 | Press 3 could not produce due to molding void at SIP (1-4-19), linked to press imbalance and vacuum release issue | Mechanical / Process / Vacuum / Mold balance | Monitoring | [View detail](./2021/2021-07-10-molding-fqmld00143-press3-void.md) |
| INC-2022-07-05-MOLDING-EQMLD00154-TABLE-ROTATION-DAMAGE | 2022-07-05 | Molding | EQMLD00154 / Table rotation | Table rotation move error caused 1 panel damage because sensor 1S12 detected panel incorrectly while the panel was still hanging out of the leadframe handle | Mechanical / Sensor / Transfer / Control | Recovered / Monitoring | [View detail](./2022/2022-07-05-molding-eqmld00154-table-rotation-panel-damage.md) |
| INC-2022-07-29-MOLDING-C85-SMALL-BLEEDING | 2022-07-29 | Molding | EQMLD000154 / C8.5 small | Compound bleeding found at fiducial mark; machine condition, mold balance, transfer profile, and board/cavity vacuum were checked and found normal, then moldchase cleaning/maintenance control was strengthened | Process / Quality / Moldchase / Compound | Monitoring | [View detail](./2022/2022-07-29-molding-c85-small-bleeding.md) |
| INC-2022-09-06-MOLDING-EQMLD00147-C85BIG-P2-CAVITYVACUUM | 2022-09-06 | Molding | EQMLD00147 / C8.5 BIG / Press 2 | Cavity vacuum before mold was too high (>30 hPa) because the vacuum tube at the heater block degraded from long-term high temperature exposure and caused vacuum leakage | Utility / Process / Vacuum / Material | Monitoring | [View detail](./2022/2022-09-06-molding-eqmld00147-c85big-press2-cavity-vacuum-too-high.md) |
| INC-2022-10-07-MOLDING-C85BIG-SHIFT-EQMLD00147-P2L-SHOT9 | 2022-10-07 | Molding | EQMLD00147 / Press 2 LEFT / Shot 9 | One panel showed molding shift offset (X-axis 0.78 mm) at C8.5 Big; machine alarm and operator handling were normal, and the suspected mechanism was abnormal panel condition before molding causing incorrect position in moldchase and top mold pin damage | Process / Mechanical / Positioning / Moldchase | Follow-up after setting change | [View detail](./2022/2022-10-07-molding-c85big-shift-eqmld00147-p2l-shot9.md) |
| INC-2022-10-11-MOLDING-C85BIG-CRACK-6PCS-EQMLD00147 | 2022-10-11 | Molding | EQMLD00147 / C8.5 Big | 6 pcs cracked because the brake shaft of the leadframe handler was broken and could not hold PCB during high-speed leadframe-handle movement | Mechanical / Transfer / Handling / Process | Recovered / Monitoring | [View detail](./2022/2022-10-11-molding-c85big-crack-6pcs-eqmld00147.md) |
| INC-2022-10-10-MOLDING-C85BIG-PELLET-SUPPLY-ISSUE-EQMLD000147 | 2022-10-10 | Molding | EQMLD000147 / Pellet supply | Pellet supply issue occurred because the pellet insert was not good and could not hold compound, causing compound drop during pellet supply into moldchase | Mechanical / Process / Pellet Supply / Material | Recovered / Monitoring | [View detail](./2022/2022-10-10-molding-c85big-pellet-supply-issue-eqmld000147.md) |
| INC-2022-11-28-MOLDING-C85BIG-MOLD-INCOMPLETE-EQMLD00147-P3 | 2022-11-28 | Molding | EQMLD00147 / C8.5 Big / Press 3 | 2 panel mold incomplete occurred because transfer stopped before final clamp force; root cause was linked to final clamping error and abnormal transfer profile, although FR4 / dry run / FAI became OK after recheck, Press 3 remained disabled pending vendor analysis | Mechanical / Process / Clamp / Transfer Profile | Vendor analysis pending | [View detail](./2022/2022-11-28-molding-c85big-mold-incomplete-eqmld00147-p3.md) |
| INC-2023-03-03-MOLDING-C85SMALL-PUSHER-ERROR-EQMLD00146 | 2023-03-03 | Molding | EQMLD00146 / C8.5 Small | Pusher error occurred while pushing leadframes to the leadframe handler because sensor 3S7B signal was unstable due to sender/receiver misalignment; machine recovered after sensor realignment and adjustment | Sensor / Control / Transfer / Mechanical | Recovered / Monitoring | [View detail](./2023/2023-03-03-molding-c85small-pusher-error-eqmld00146.md) |
| INC-2023-03-16-MOLDING-C85SMALL-BOTTOM-SKIRTS-MOVE-ERROR-EQMLD00146 | 2023-03-16 | Molding | EQMLD00146 / C8.5 Small | Bottom skirts move error occurred because cylinder force was too low to push the shaft to the limit-sensor detected position, so bottom skirts could not move up normally | Mechanical / Pneumatic / Sensor / Control | Recovered / Monitoring | [View detail](./2023/2023-03-16-molding-c85small-bottom-skirts-move-error-eqmld00146.md) |
| INC-2023-12-11-MOLDING-C85BIG-SHIFT-EQMLD000147 | 2023-12-11 | Molding | EQMLD000147 / C8.5 Big | Repeated molding shift was correlated with clamp-force-related abnormalities in the molding logfile; after right cylinder clamp force was changed and reposition logic was added, no further clamp-force or molding-shift issue was reported in the timeline | Mechanical / Process / Clamp / Cylinder / Positioning | Monitoring after action | [View detail](./2023/2023-12-11-molding-c85big-shift-eqmld000147.md) |
| INC-2023-12-21-MOLDING-C85SMALL-CYLINDER-ERROR-EQMLD00146-P1 | 2023-12-21 | Molding | EQMLD00146 / C8.5 Small / Press 1 | Cylinder error occurred because the left clamp cylinder could not apply high clamp force; clamp force Left/Right was 13/344, and machine recovered after replacing the left cylinder, recalibrating Press 1, and confirming clamp force Left/Right = 272/277 | Mechanical / Clamp / Cylinder / Control | Recovered / Monitoring | [View detail](./2023/2023-12-21-molding-c85small-cylinder-error-eqmld00146-p1.md) |
| INC-2023-12-21-MOLDING-154-EAP-SYSTEM-ISSUE-EQMLD000154 | 2023-12-21 | Molding | EQMLD000154 / C8.5 Big | Machine could not run by EAP because Fico vision was left turned off after dry-run, so barcode was not scanned and the generated .ttt data missed panel SN for EAP processing | IT / Detection / Control / Human | Recovered / Preventive action added | [View detail](./2023/2023-12-21-molding-154-eap-system-issue-eqmld000154.md) |
| INC-2024-01-30-MOLDING-C85BIG-CRACK-MOLD-EQMLD000154 | 2024-01-30 | Molding | EQMLD000154 / C8.5 Big / Press 1 | 5 SIP crack-mold issue occurred repeatedly at SIP No.1 on Press 1 while transfer pressure, clamp force, and press balance checks were normal; corrective direction focused on mold chase maintenance, clamp-block vacuum-hole inspection, and material-input double check | Process / Moldchase / Vacuum / Quality | Monitoring after maintenance | [View detail](./2024/2024-01-30-molding-c85big-crack-mold-eqmld000154.md) |
| INC-2024-02-19-MOLDING-C85BIG-CRACK-MOLD-EQMLD00154-P1 | 2024-02-19 | Molding | EQMLD00154 / C8.5 Big / Press 1 | 5 SIP crack-mold issue was reported on Press 1; machine logs, transfer pressure, clamp force, and mold-chase balance checks were normal, so the corrective direction focused on mold-chase maintenance history, clamp-block vacuum-hole verification, and ME double-check of mold compound and PCB input | Process / Moldchase / Vacuum / Quality | Monitoring after verification | [View detail](./2024/2024-02-19-molding-c85big-crack-mold-eqmld00154-p1.md) |
| INC-2024-04-10-MOLDING-C85SMALL-MOLD-INCOMPLETE-EQMLD00146-P1 | 2024-04-10 | Molding | EQMLD00146 / C8.5 Small / Press 1 | Mold incomplete occurred because cull from Shot 1 remained stuck in the top mold chase after a long machine stop; PD did not perform required small cleaning after stop >2 hours, EQ removed panel manually after Shot 1 alarm but did not fully verify top mold chase, and Shot 2 then failed with TPC pressure-sensor-out-of-range alarm | Process / Moldchase / Human / Transfer Pressure | Corrective action defined / Monitoring | [View detail](./2024/2024-04-10-molding-c85small-mold-incomplete-eqmld00146-p1.md) |
| INC-2024-10-01-MOLDING-C85SMALL-OVERFLOW-EQMLD00146-P2 | 2024-10-01 | Molding | EQMLD00146 / C8.5 Small / Press 2 | Molding overflow occurred because damaged pellet-gripper rubber could not hold compound, causing one extra pellet to drop; low sensor sensitivity also failed to detect the dropped compound fast enough | Process / Mechanical / Sensor / Pellet Supply | Corrective action done / Monitoring | [View detail](./2024/2024-10-01-molding-c85small-overflow-eqmld00146-p2.md) |
| INC-2024-11-20-MOLDING-C85SMALL-CRACK-EQMLD00146-P3 | 2024-11-20 | Molding | EQMLD00146 / C8.5 Small / Press 3 | Molding crack occurred because OP forgot to supply conditioning compound into mold chase at the last conditioning step, so the mold-chase conditioning layer was not good and the top of panel stuck on top cavity after molding; when mold opened, release force caused very small crack that could not be detected by visual inspection | Process / Human / Moldchase / Transfer Time | Corrective action defined / Monitoring | [View detail](./2024/2024-11-20-molding-c85small-crack-eqmld00146-p3.md) |
| INC-2024-11-22-MOLDING-MODEL-SERVER-CANNOT-READ-DATABASE-EQMLD00146 | 2024-11-22 | Molding | EQMLD00146 / C8.5 Small | Model server could not read model data from database; PC screen lagged, control was lost, software could not be opened after restart, and vendor analysis confirmed software conflict / corrupted database file rather than recipe database issue | IT / Software / Database / PC | Recovered / Preventive action defined | [View detail](./2024/2024-11-22-molding-model-server-cannot-read-database-eqmld00146.md) |
| INC-2024-12-11-MOLDING-VACUUM-CHAMBER-TEST-FAIL-EQMLD000146-P3 | 2024-12-11 | Molding | EQMLD000146 / C8.5 Small / Press 3 | Functional test of vacuum chamber mold failed because air leakage at the drain separator filter caused vacuum actual value to rise to 459 hPa; the filter cover was loose and vacuum exceeded the allowable limit | Utility / Vacuum / Mechanical / Maintenance | Recovered / Preventive action defined | [View detail](./2024/2024-12-11-molding-vacuum-chamber-test-fail-eqmld000146-p3.md) |
| INC-2025-04-01-MOLDING-EAP-CANNOT-CONNECT-EQMLD00146 | 2025-04-01 | Molding | EQMLD00146 / C8.5 Small | EAP could not connect with machine after restart because communication state auto-changed to Offline, MMI showed control state ON, but EAP still alarmed equipment not online until SMD changed Secgems-related setting so the machine could reconnect automatically | IT / Software / Communication / Control / Human | Recovered / Preventive action defined | [View detail](./2025/2025-04-01-molding-eap-cannot-connect-eqmld00146.md) |
| INC-2025-03-13-MOLDING-C105SMALL-CRACK-EQMLD000146-P2 | 2025-03-13 | Molding | EQMLD000146 / C10.5 Small / Press 2 | Molding crack occurred because a small remaining cull dropped onto the panel after knife cutting, then the compound handler pushed the panel out of mold chase and the remaining small cull dropped on top of the panel, creating repeated crack at the same location that PD could not detect visually | Process / Mechanical / Cull / Anti-warpage | DOE planned / Modification pending | [View detail](./2025/2025-03-13-molding-c105small-crack-eqmld000146-p2.md) |
| INC-2024-12-11-MOLDING-VACUUM-CHAMBER-TEST-FAIL-EQMLD000146-P3 | 2024-12-11 | Molding | EQMLD000146 / Small / Press 3 | Functional test vacuum chamber mold failed because air leakage at the drain separator filter caused vacuum actual value to rise to 459 hPa; the filter cover was loose and vacuum exceeded the allowable limit | Utility / Vacuum / Mechanical / Maintenance | Recovered / Preventive action defined | [View detail](./2024/2024-12-11-molding-vacuum-chamber-test-fail-eqmld000146-p3.md) |
| INC-2025-03-26-WATERCLEAN-MOTOR-MIXING-PUMP-OVERLOAD-EQDIW000021 | 2025-03-26 | Water Clean | EQDIW000021 / SMT1 & SMT2 / C8.5 Big & Small | Motor mixing pump overload occurred because the rotation shaft bearing became stuck by dirty buildup, so the motor could not rotate normally and the mixing tank could not run automatically until EQ cleaned and lubricated the bearing | Mechanical / Utility / Motor / Bearing | Recovered / PM item added | [View detail](./2025/2025-03-26-water-clean-motor-mixing-pump-overload-eqdiw000021.md) |
| INC-2025-04-16-MOLDING-C85BIG-OVERFLOW-EQMLD00154-P2 | 2025-04-16 | Molding | EQMLD00154 / C8.5 Big / Press 2 | Molding overflow repeated on Press 2 even after shim balance and cylinder replacement; paper-clamping balance, transfer pressure profile, and cavity foreign-object checks were normal, and final root cause was identified as poor top-chase O-ring quality with lower-than-standard height causing cavity imbalance | Process / Mechanical / Moldchase / O-ring / Cavity balance | Recovered after O-ring replacement / Monitoring | [View detail](./2025/2025-04-16-molding-c85big-overflow-eqmld00154-p2.md) |
| INC-2025-04-17-MOLDING-INCOMPLETE-MOLDING-WW16-SYS851380-P3 | 2025-04-17 | Molding | WW16 / system#851380 / Press 3 | Incomplete molding happened when system#851380 Press 3 suddenly triggered “Unexpected transfer error” during pellet transfer, causing incomplete fill and 2 strips rejected; no clear mechanical abnormality was found and current hypothesis points to a software-forced stop condition during transfer | Control / Software / Transfer / Process | Helpdesk / service analysis pending | [View detail](./2025/2025-04-17-molding-incomplete-molding-ww16-sys851380-p3.md) |
| INC-2025-06-05-MOLDING-C105BIG-CAVITY-DAMAGE-MOLDCHASE-P85136053 | 2025-06-05 | Molding | C10.5 Big mold chase / Mold chase ID P85136053 | Cavity was damaged during disassembly because EQ used screws and hammer to push cavity out while 4 screws at the venting position were still not removed; the wrong removal method from C10.5 Small was applied to C10.5 Big mold chase | Human / Mechanical / Moldchase / Maintenance | Corrective & preventive action defined | [View detail](./2025/2025-06-05-molding-c105big-cavity-damage-moldchase-p85136053.md) |
| INC-2025-06-18-MOLDING-PANEL-BROKEN-EQMLD00154 | 2025-06-18 | Molding | EQMLD00154 / C8.5 Small | Panel broken occurred because the brake shaft inside anti-warpage was offset after OP used air gun directly during Big Cleaning, so the brake shaft could not clamp the PCB firmly while moving from leadframe handler to cassette and 3 pcs scrap were generated | Mechanical / Human / Handling / Brake shaft | Recovered / Training corrective defined | [View detail](./2025/2025-06-18-molding-panel-broken-eqmld00154.md) |
| INC-2025-06-25-MOLDING-PANEL-DAMAGED-EQMLD00158 | 2025-06-25 | Molding | EQMLD00158 / Panel damaged | Panel PCB was damaged because compound cull remained on nozzle; after the panel finished mold cycle, the compound handle moved into mold chase to pick the remained cull, the remained cull touched the panel, and nozzle movement then impacted the panel, damaging 1 SIP at location 31 | Process / Mechanical / Nozzle / Vacuum / Air path | Monitoring after nozzle-path cleaning | [View detail](./2025/2025-06-25-molding-panel-damaged-eqmld00158.md) |
| INC-2025-07-03-ATTIS-LASER155-EXTERNAL-GATE-DISABLE-EQLAS00155 | 2025-07-03 | Laser | EQLAS00155 / Attis Laser #155 | External gate disable occurred during FAI; logfile and spectra-physics check showed external gate status was disabled, so the laser computer could not control laser beam automatic close/open and 5 SIP NG were detected | Control / Software / Laser head / Interlock | Vendor check pending / Software preventive action required | [View detail](./2025/2025-07-03-attis-laser155-external-gate-disable-eqlas00155.md) |
| INC-2026-03-15-MOLDING-LEFT-LEADFRAME-PUSHER-NOT-IN-POSITION-EQMLD00146 | 2026-03-15 | Molding | EQMLD00146 / C10.5 Small | Left lead-frame pusher not in position alarm occurred at machine #146; mold-chase condition and transfer profile were normal, driver replacement did not solve the issue, and the real failure source was the left-pusher motor because after motor replacement the dry-run by FR4 ran normally without recurring alarm | Mechanical / Control / Motor / Driver | Recovered after motor replacement / Monitoring | [View detail](./2026/2026-03-15-molding-left-leadframe-pusher-not-in-position-eqmld00146.md) |
| INC-2026-02-26-MOLDCHASE-C105SMALL-VENTING-DAMAGED | 2026-02-26 | Molding | C10.5 Small mold chase / venting | Venting was damaged during assembly because M4x16 screws were used on a venting seat depth of 4.5 mm with mold-chase base thickness 11.2 mm, so the screw bottomed out in the threaded hole and applied force on the thinnest area of the venting | Mechanical / Assembly / Human / Mold chase | Corrective action done / Vendor investigation pending | [View detail](./2026/2026-02-26-moldchase-c105small-venting-damaged.md) |
| INC-2026-03-15-MOLDING-LEFT-LEADFRAME-PUSHER-NOT-IN-POSITION-EQMLD00146 | 2026-03-15 | Molding | EQMLD00146 / C10.5 Small | Left lead-frame pusher not in position alarm occurred at machine #146; mold-chase condition and transfer profile were normal, driver replacement did not solve the issue, and the real failure source was the left-pusher motor because after motor replacement the dry-run by FR4 ran normally without recurring alarm | Mechanical / Control / Motor / Driver | Recovered after motor replacement / Monitoring | [View detail](./2026/2026-03-15-molding-left-leadframe-pusher-not-in-position-eqmld00146.md) |
| INC-2025-01-13-MOLDING-C105SMALL-INCOMPLETE-MOLDING-SYS851380-P3 | 2025-01-13 | Molding | system#851380 / C10.5 Small / Press 3 | Incomplete molding happened on Press 3 because transfer stopped abnormally and did not follow recipe profile; common alarms, mold-chase condition, clamp balance, and normal FAI shot profile were all checked OK, but the issue shot showed abnormal transfer profile, and vendor-side analysis later continued on transfer stopping logic | Process / Transfer / Control / Vendor analysis | Short-term containment done / Vendor analysis pending | [View detail](./2025/2025-01-13-molding-c105small-incomplete-molding-sys851380-p3.md) |
| INC-2026-01-06-MOLDING-ATTIS-HEATING-POWER-CORD-DAMAGED-EQMLD00157 | 2026-01-06 | Molding | EQMLD00157 / Attis | Leadframe handler temperature error occurred because the heating-plate power cord was damaged and 220V power supply was lost, causing 54 panels to become Q-time affected until EQ reconnected the broken power cord and restored machine operation | Electrical / Utility / Wiring / Heating | Recovered after reconnection / Replacement pending | [View detail](./2026/2026-01-06-molding-attis-heating-power-cord-damaged-eqmld00157.md) |
| INC-2026-06-05-MOLDING-CAVITY-VACUUM-BEFORE-TRANSFER-ERROR-EQMLD000146 | 2026-06-05 | Molding | EQMLD000146 / C10.5 N244S / Press 3 | Cavity vacuum before transfer error happened at Press 3; mold-chase area cleaning still did not remove the alarm, manual vacuum check by FR4 was normal (<30 hPa), and after swapping mold chase from Press 2 to Press 3 the product ran normally, confirming mold chase issue and requiring maintenance plus replacement of all O-rings | Process / Vacuum / Moldchase / Maintenance | Corrective action completed / Verification in day shift | [View detail](./2026/2026-06-05-molding-cavity-vacuum-before-transfer-error-eqmld000146.md) |
| INC-2022-06-29-CUTTING-DRY-ICE-SIP-FALL-TO-FLOOR-EQDIC000028 | 2022-06-29 | Cutting Dry Ice | EQDIC000028 / C8.5 Small | SIP fell to floor during magazine change because EQ did not check that one carrier still remained at the top side of the magazine before lifting the empty magazine, causing 22 pcs NG | Human / Handling / Magazine / Process | Corrective action defined / Training required | [View detail](./2022/2022-06-29-cutting-dry-ice-sip-fall-to-floor-eqdic000028.md) |
| INC-2022-10-08-CUTTING-DRY-ICE-SERVO-MOTOR-ERROR-EQDIC000028 | 2022-10-08 | Cutting Dry Ice | EQDIC000028 / C8.5 Small | Servo motor error happened because the conveyor could not move out to adjust conveyor width, and checking found the conveyor loading was stuck at the outside position; EQ cleaned dust at the motion axis, greased the conveyor axis, reset Servo Motor MCB #120, and machine recovered at 01:00 on 09/10/2022 | Mechanical / Servo / Conveyor / Motion axis | Recovered after cleaning, greasing, and reset | [View detail](./2022/2022-10-08-cutting-dry-ice-servo-motor-error-eqdic000028.md) |
| INC-2022-10-27-CUTTING-DRY-ICE-SIP-DAMAGED-EQDIC000028 | 2022-10-27 | Cutting Dry Ice | EQDIC000028 / C8.5 Small | SIP was damaged because the clean-stage board-detection sensor was dusty and did not detect the carrier, PD reset the alarm without checking actual status, one carrier remained in clean area, and machine created double carrier condition that broke 5 SIPs | Sensor / Human / Detection / Carrier handling | Recovered after sensor cleaning / OCAP & PM update required | [View detail](./2022/2022-10-27-cutting-dry-ice-sip-damaged-eqdic000028.md) |
| INC-2023-02-23-CUTTING-DRY-ICE-G1-G2-PCB-CRACKED-EQDIC000028 | 2023-02-23 | Cutting Dry Ice | EQDIC000028 / C8.5 Small | G1 and G2 of PCB were cracked with 10 EA NG; timeline shows PD highlighted VI085 at FVI, ME/EQ rechecked machine condition, and corrective action focused on locking the air pressure regulator and checking air pressure every 2 hours, indicating an air-pressure-related process risk | Process / Utility / Air pressure / Human control | Corrective action defined / Tracking required | [View detail](./2023/2023-02-23-cutting-dry-ice-g1-g2-pcb-cracked-eqdic000028.md) |
| INC-2023-03-09-CUTTING-DRY-ICE-SIP-DAMAGED-EQDIC000028 | 2023-03-09 | Cutting Dry Ice | EQDIC000028 / C8.5 Small | Broken SIP happened because sensor i0-24 could not detect carrier No.7 and conveyor did not transfer carrier No.7 after it had already moved out of magazine, so magazine continued moving down and pushed carrier No.8, causing carrier No.7 to impact carrier No.8 and SIP to fall down and be damaged | Sensor / Conveyor / Detection / Handling | Vendor action in progress / Software improvement required | [View detail](./2023/2023-03-09-cutting-dry-ice-sip-damaged-eqdic000028.md) |
| INC-2026-05-03-CUTTING-DRY-ICE-ROBOT-ARM-INITIAL-FAIL-EQDIC000040 | 2026-05-03 | Cutting Dry Ice | EQDIC000040 / N240 | Machine #40 could not run because the EPSON robot arm failed to initialize after machine power-on; analysis indicated EPSON robot control-board battery (LITHIUM ER17330V) issue after a long machine-off period during facility maintenance power shutdown | Electrical / Control / Robot arm / Battery | Spare prepared / Vendor calibration ongoing | [View detail](./2026/2026-05-03-cutting-dry-ice-robot-arm-initial-fail-eqdic000040.md) |
| INC-2026-06-24-CUTTING-DRY-ICE-CORNER-CRACK-EQDIC00028 | 2026-06-24 | Cutting Dry Ice | EQDIC00028 / C10.5 Big | Corner crack (4 pcs) was detected after FAI; machine parameter, mask direction, pedestal, nozzle angle, dry-ice weight, cold-jet blade appearance, and nozzle-to-SIP distance were all checked normal, and corrective action focused on replacing the cold-jet blade and switching input from DIC #28 to DIC #27 | Process / Mechanical / Cold Jet / Blade | Corrective action done / Half-year PM update required | [View detail](./2026/2026-06-24-cutting-dry-ice-corner-crack-eqdic00028.md) |
| INC-2026-01-27-SAW73-SCRATCHES-ON-PCB-SURFACE-JIGSAW73 | 2026-01-27 | Jigsaw | Jigsaw#73 / C10.5S | Scratches on PCB surface were found after Jigsaw process; machine parameters, recipe, blade setting, vacuum, chuck table position, and spindle were normal, and the actual root cause was NG gap between blade nozzle #1 and panel, which was corrected to 4.3 mm and confirmed OK by bare-panel test and FAI | Mechanical / Process / Gap / Blade nozzle | Recovered after gap adjustment / Preventive check required | [View detail](./2026/2026-01-27-saw73-scratches-on-pcb-surface-jigsaw73.md)
| INC-2026-01-11-SPT51-CHB43-TRANSMISSION-TIME-OUT-ALARM | 2026-01-11 | Sputter | SPT#51 / C10.5 Small | SPT#51 triggered CHB42-CHB43 Transmission Time Out alarm with 1 tray affected; analysis found weak laser output and laser-tube error, and chamber inspection also showed cathode #8 short circuit / DC power alarm caused by peeling on the cathode clamp, so the machine was recovered by replacing the laser tube, cleaning chamber, and replacing cathode clamps | Process / Mechanical / Laser tube / Cathode clamp / DC power | Recovered after part replacement / Vendor cleaning control required | [View detail](./2026/2026-01-11-spt51-chb43-transmission-time-out-alarm.md) |
| INC-2026-01-21-SPT58-DC4-POWER-ALARM | 2026-01-21 | Sputter | Sputter#58 / C10.5 | DC4 Power Alarm happened while machine was running normally; EQ confirmed Cathode 4 was OK, detected abnormal DC4 power output value, replaced DC4 power, and machine recovered normally with FAI OK | Electrical / Power / Cathode / DC4 | Recovered after DC4 replacement / Monitor & vendor repair follow-up | [View detail](./2026/2026-01-21-spt58-dc4-power-alarm.md) |
| INC-2026-01-30-SPT58-DC7-POWER-ALARM | 2026-01-30 | Sputter | Sputter#58 / C10.5 | DC7 Power Alarm happened while machine was running normally; EQ confirmed Cathode#7 was OK, detected abnormal DC7 power output value (9.55 kΩ vs normal ~245 kΩ), replaced DC7 power, and machine recovered normally with FAI OK | Electrical / Power / Cathode / DC7 | Recovered after DC7 replacement / Monitor & vendor repair follow-up | [View detail](./2026/2026-01-30-spt58-dc7-power-alarm.md) |
| INC-2026-01-11-SPT51-CHB43-TRANSMISSION-TIME-OUT-ALARM | 2026-01-11 | Sputter | Sputter#51 / C10.5 Small | CHB42-CHB43 Transmission Time Out alarm happened with 1 tray affected; analysis found weak laser caused by laser-tube error and copper layer peeling adhering to the laser-tube tip, while CHB43 side also showed cathode #8 short circuit / DC8 power abnormality caused by peeling on the cathode clamp, so the machine was recovered by replacing the laser tube, cleaning the chamber, and replacing all cathode clamps | Process / Mechanical / Laser tube / Cathode clamp / DC power | Recovered after part replacement / Vendor cleaning control required | [View detail](./2026/2026-01-11-spt51-chb43-transmission-time-out-alarm.md) |
| INC-2026-01-22-SAW73-BALL-VISION-ERROR-JIGSAW73 | 2026-01-22 | Jigsaw | Jigsaw#73 / C10.5S | Ball Vision error occurred with alarm “2nd Vision Result Stop”; machine parameter, blade setting, vacuum, chuck table, and nozzle were all normal, but blade cycle-time and SIP error position indicated end-of-cycle blade issue together with suspected panel curvature affecting cutting | Process / Mechanical / Vision / Blade / Panel | Recovered after blade replacement / Monitoring required | [View detail](./2026/2026-01-22-saw73-ball-vision-error-jigsaw73.md) |
| INC-2026-04-17-JIGSAW58-WATER-PRESSURE-TANK-LEAK-EQSAW00058 | 2026-04-17 | Jigsaw | EQSAW00058 / Jigsaw#58 | Water pressure tank broke and caused DI water leakage under high pressure; issue did not trigger machine alarm because residual water remained inside system, so leakage appeared externally on production line | Utility / Mechanical / Water system / Tank | Recovered after tank replacement / Leak control required | [View detail](./2026/2026-04-17-jigsaw58-water-pressure-tank-leak-eqsaw00058.md) |
| INC-2026-04-10-SPT58-M8-TRANSPORTATION-MALFUNCTION | 2026-04-10 | Sputter | Sputter#58 / C10.5 Small | M8 transportation malfunction alarm (ALM2670) occurred due to belt motor jam; EQ found tray stuck during inner transport and confirmed belt motor NG caused by continuous operation reaching service limit, so motor was replaced and machine recovered normally with FAI OK | Mechanical / Transport / Motor / Belt | Recovered after motor replacement / PM interval control required | [View detail](./2026/2026-04-10-spt58-m8-transportation-malfunction.md) |
| INC-2026-04-17-SPT61-DC1-POWER-ALARM | 2026-04-17 | Sputter | Sputter#61 / Attis | DC1 Power Alarm occurred during normal operation; EQ confirmed DC1 NG and detected short cathode at Cathode 1, requiring stop machine, cleaning, and replacing cathode clamp to recover machine operation | Electrical / Power / Cathode / Clamp | Recovered after clamp replacement / Vendor surface control required | [View detail](./2026/2026-04-17-spt61-dc1-power-alarm.md) |
| INC-2026-XX-XX-SAW58-DIMENSION-FAILED-JIGSAW58 | 2026-XX-XX | Jigsaw | EQSAW00058 / C10.5 | Panel dimension failed because two panels overlapped during cutting; unit picker failed to pick completed part, causing next panel to be placed on previous panel, resulting in double cutting and one unfinished panel while another failed dimension spec | Process / Handling / Vacuum / Positioning | Containment done / Operator handling control required | [View detail](./2026/2026-XX-XX-saw58-dimension-failed-jigsaw58.md) |
| INC-2026-05-12-SPT58-DC5-POWER-ALARM | 2026-05-12 | Sputter | Sputter#58 / C10.5 Small | DC5 Power Alarm occurred during normal operation; EQ confirmed DC5 defective and replaced DC power after shutting down DC and water lines, allowing machine to continue coating normally without NG impact | Electrical / Power / DC / Utility | Recovered after DC replacement / Spare control required | [View detail](./2026/2026-05-12-spt58-dc5-power-alarm.md) |
| INC-2026-06-18-SPT51-CH4-3-TRANSMISSION-TIMEOUT | 2026-06-18 | Sputter | EQSPT00051 / C10.5 | CH4-3 transmission timeout alarm occurred due to motor coupling loosening from damaged fixing screw; long-term rubbing caused coupling to disengage, leading to transmission failure and motor driver communication error until coupling and driver were replaced | Mechanical / Transmission / Motor / Coupling | Recovered after coupling reinstall & driver replacement / PM screw control required | [View detail](./2026/2026-06-18-spt51-ch4-3-transmission-timeout.md) |
| INC-2026-07-01-SPT58-EMERGENCY-STOP-ALARM | 2026-07-01 | Sputter | EQSPT00058 / C10.5 | Machine shut down due to emergency stop button being pressed at unloader position; no internal electrical failure was found, and system recovered after resetting EMO, confirming human operation as root cause | Human / Safety / Emergency / Operation | Recovered after EMO reset / CCTV investigation required | [View detail](./2026/2026-07-01-spt58-emergency-stop-alarm.md) |
| INC-2026-07-01-SPT58-EMERGENCY-STOP-ALARM | 2026-07-01 | Sputter | EQSPT00058 / C10.5 | Machine shut down due to emergency alarm caused by EMO button pressed at unloader position; electrical system check confirmed no failure, and machine recovered after resetting EMO and verifying power supply condition | Human / Safety / Emergency / Operation | Recovered after EMO reset / CCTV confirmation required | [View detail](./2026/2026-07-01-spt58-emergency-stop-alarm.md) |
| INC-2026-04-13-LASER152-CUTTING-SHIFT-DURING-FAI | 2026-04-13 | Laser | Laser#152 / C10.5 | Laser cutting shift occurred during FAI after maintenance; machine lost X‑Y alignment leading to cross deviation and scrap, caused by performing FAI before ME/IPQC confirmed machine readiness and lack of machine release control between EQ/ME/QA and PD | Process / Control / Alignment / Communication | Contained by realignment / Release control system required | [View detail](./2026/2026-04-13-laser152-cutting-shift-during-fai.md) |
| INC-2026-03-10-LASER222-CARRIER-SN-NOT-MATCH-MODEL | 2026-03-10 | Laser | EQLAS00222 / C10.5 | Machine alarm “Carrier SN not match with Model” caused by PC virus infection that generated excessive files and deleted executable files, leading to data transfer errors and system mismatch; machine recovered after restoring software and data on handler PC | IT / Software / Communication / Data transfer | Recovered after system restore / Virus control required | [View detail](./2026/2026-03-10-laser222-carrier-sn-not-match-model.md) |
| INC-2026-02-25-LASER234-COMPOUND-REMAINS-SIDE | 2026-02-25 | Laser | EQLAS00234 / C10.5 | Some SIPs showed compound remains at the side after laser ablation; all machine parameters (power, vacuum, alignment, Z-focus, lens) were within spec, and no abnormal found in FAI/MBO, indicating process or upstream-related issue still under investigation | Process / Laser / Material / Unknown | Ongoing root cause investigation with vendor | [View detail](./2026/2026-02-25-laser234-compound-remains-side.md) |
| INC-2026-02-05-DIC38-LANE-A-READER-2D-UNSTABLE | 2026-02-05 | Dry Ice | EQDIC00038 / C10.5 | Lane A 2D reader unstable with intermittent “2D reader fault” alarm due to insufficient fine‑tuning of scanner focus and position, causing blurred barcode images and inconsistent decoding | Sensor / Vision / Scanner / Alignment | Recovered after scanner re‑tuning / Software update ongoing | [View detail](./2026/2026-02-05-dic38-lane-a-reader-2d-unstable.md) |
| INC-2026-03-12-LASER177-CORNER-SPUTTER-PEELING | 2026-03-12 | Laser | EQLAS00177 / C10.5 | Corner sputter peeling observed with darkened edge on SIPs; all machine conditions (laser power, alignment, vacuum, lens, Z-focus) were confirmed normal and stable, indicating potential process interaction or upstream-related issue under investigation | Process / Laser / Surface condition / Unknown | Root cause investigation ongoing with ME team | [View detail](./2026/2026-03-12-laser177-corner-sputter-peeling.md) |
| INC-2026-04-20-LASER178-PANEL-SCRAP-DURING-PM | 2026-04-20 | Laser | EQLAS00178 / C10.5 | Panel scrap occurred during PM because height check was mistakenly done using MP panel instead of bare panel, combined with lack of onsite verification and procedure violation by DL | Human / Process / PM procedure / Training | Recovered after retraining & SOP update | [View detail](./2026/2026-04-20-laser178-panel-scrap-during-pm.md)
| INC-2026-02-24-LASER227-CARRIER-DROP-ISSUE | 2026-02-24 | Laser | EQLAS00227 / C10.5 | Carrier dropped due to ULD panel jam recovery with improper operation; operator switched ULD from Auto to Manual and did not confirm panel fully cleared, while laser table continued moving and collided with partially discharged carrier causing drop and 2 SIP NG | Human / Mechanical / Transfer / Sensor coverage | Recovered after process control / Sensor position improved | [View detail](./2026/2026-02-24-laser227-carrier-drop-issue.md) |
| INC-2026-04-18-LASER227-PANEL-POPPED-OUT-CARRIER | 2026-04-18 | Laser | EQLAS00227 / C10.5 | Panel popped out of carrier during laser operation when manual power check was performed without verifying machine status; laser table moved while panel had not fully exited, leading to collision and panel ejection | Human / Process / Transfer / Interlock | Recovered after training & control update | [View detail](./2026/2026-04-18-laser227-panel-popped-out-carrier.md) |
| INC-2026-03-17-DIC23-SMD-FALSE-ERROR | 2026-03-17 | Dry Ice | EQDIC00023 / C10.5 | SMD box shows false alarm where machine operates normally but system records error status due to mismatch between actual machine condition and SMD signal interpretation, causing false error reporting without production impact | Sensor / System / Communication / False detection | No impact / SMD investigation ongoing | [View detail](./2026/2026-03-17-dic23-smd-false-error.md) |
| INC-2026-XX-XX-DIC43-CYCLE-TIME-HIGH | 2026-XX-XX | Dry Ice | EQDIC00043 / C10.5 | Cycle time in automatic mode is higher than manual mode due to additional transfer, loading and unloading motions through multiple mechanisms, even though cleaning process time is identical, resulting in CT exceeding target and reducing capacity | Process / Automation / Transfer / Capacity | Optimization ongoing with IE/EQ/vendor to reduce CT | [View detail](./2026/2026-XX-XX-dic43-cycle-time-high.md)
| INC-2026-06-11-LASER232-PANEL-DROPPED | 2026-06-11 | Laser | EQLAS00232 / C10.5 | Panel dropped inside machine because lift encountered fault but no error signal was sent to the laser system, allowing transfer to continue while conveyor was not running, causing panel to be stuck between machines and eventually fall | Control / Interface / Transfer / Communication | Recovered temporarily / Communication fix required between machines | [View detail](./2026/2026-06-11-laser232-panel-dropped.md)|
| INC-2022-01-11-UNDERFILL-SPILL-GLUE-ISSUE-DISPENSE135 | 2022-01-11 | Underfill | 135# Dispense machine / Valve 1 | Glue spill occurred at PCB location of valve 1 because valve 1 glue weight was 0.08 mg/dot higher than valve 2 and exceeded the spec limit (<0.05 mg/dot difference); the needle of valve 1 was much more worn than valve 2 | Process / Dispense / Needle wear / Underfill | Recovered after needle replacement / Pre-setup needle check required | [View detail](./2022/2022-01-11-underfill-spill-glue-issue-dispense135.md)
| INC-2022-04-24-UNDERFILL-DISPENSE-CAN-CONNECTION-ERROR-136 | 2022-04-24 | Underfill | 136# Dispense machine / Big model line | CAN connection error occurred on Underfill 136# Dispense machine and delayed big-model MP plan; Heater 1 hardware and Fluidmove/Windows recovery checks were normal, logfile showed CAN reply timeout, and root cause was traced to abnormal PWA SDHC V6 #2 board which was replaced and re-configured to recover the machine | Control / Communication / Board / CAN | Recovered after SDHC board replacement / Yearly PM item added | [View detail](./2022/2022-04-24-underfill-dispense-can-connection-error-136.md)|
| INC-2022-09-06-CURING-DOOR-OVEN-OPEN-DURING-BAKING-EQOVN00529 | 2022-09-06 | Curing | EQOVN00529 / C8.5 Big & Small | Door oven opened during baking time because the steel key height of the new oven machine was 5 mm lower than the old oven machine, causing insufficient contact area with the door lock and easy disconnection when running at high temperature or when the oven door had impact | Mechanical / Door lock / Safety / Curing | Recovered after steel-key position adjustment / New steel key requested | [View detail](./2022/2022-09-06-curing-door-oven-open-during-baking-eqovn00529.md) |
| INC-2026-01-13-CPF80-VALVE-BLOCKAGE-GLUE-WEIGHT-OUT-OF-SPEC-EQCPF00080 | 2026-01-13 | CPF | EQCPF00080 / C10.5 Small | Valve blockage and glue weight out of spec occurred because the nozzle was clogged, so the valve could not dispense glue normally and glue balance became out of spec; machine recovered after replacing and calibrating the valve, adjusting the program, and cleaning the nozzle / valve body | Process / Dispense / Valve / Nozzle clogging | Recovered after valve replacement and calibration / Monitoring | [View detail](./2026/2026-01-13-cpf80-valve-blockage-glue-weight-out-of-spec-eqcpf00080.md) |
| INC-2026-01-20-CPF81-INPUT-CONVEYOR-ERROR-EQCPF00081 | 2026-01-20 | CPF | EQCPF00081 / C10.5 Small | Input conveyor error occurred because the SFIS PC LPT port could not output the required 3V signal after scan OK; conveyor belt, barcode scan, and signal cable were all checked normal, but the measured signal line voltage sent from SFIS PC to the PLC was only 0.001V, and machine recovered after changing the PC | Control / Communication / PC / LPT / Conveyor | Recovered after PC replacement / PC repair or replacement follow-up | [View detail](./2026/2026-01-20-cpf81-input-conveyor-error-eqcpf00081.md) |
| INC-2026-03-20-CPF94-GLUE-VALVE-ERROR-EQCPF00094 | 2026-03-20 | CPF | EQCPF00094 / Attis | Glue leaked from valve and contaminated products because the valve holder / collar became loose; inspection found damaged screw thread on the holder, which caused the chamber and heater to become loose and allowed glue to leak out, while FAI and valve-maintenance records were normal | Mechanical / Process / Valve / Holder / Fastening | Recovered after holder replacement / Preventive maintenance item added | [View detail](./2026/2026-03-20-cpf94-glue-valve-error-eqcpf00094.md)
| INC-2026-04-07-CPF100-PCB-CANNOT-MOVE-AUTOMATICALLY-EQCPF00100 | 2026-04-07 | CPF | EQCPF00100 / Attis | PCB could not move automatically from conveyor because the configuration file was abnormal; conveyor hardware, manual control, and output sensor were all normal, but after dispensing the program did not control conveyor output, and root cause was identified as ACL conveyor.cpp file error | Control / Software / Conveyor / Configuration | Recovered after replacing FmXP file / Backup file created | [View detail](./2026/2026-04-07-cpf100-pcb-cannot-move-automatically-eqcpf00100.md) |
| INC-2026-04-22-CPF92-VALVE-CANNOT-PRODUCTION-EQCPF00092 | 2026-04-22 | CPF | EQCPF00092 / Attis | Valve cannot support production because valve #18 nozzle was dirty and valve #05 solenoid wire was broken; maintenance history and 30x microscope check were normal, but 160x microscope and wire inspection found the actual abnormalities, and production was restored after valve swap, wire reconnect, stocker adjustment, and nozzle cleaning | Process / Valve / Nozzle / Solenoid / CPF | Production restored / Long-term valve check updated | [View detail](./2026/2026-04-22-cpf92-valve-cannot-production-eqcpf00092.md)
| INC-2026-05-04-CPF80-NEW-PC-CANNOT-SCAN-BARCODE-EQCPF00080 | 2026-05-04 | CPF | EQCPF00080 / C10.5 | New PC could not scan barcode because the new PC’s RS232 port did not support transmitting scanner data to the PC; lot packing program version, FmXP program, shared folder, COM port connection, and conveyor output sensor were checked OK, and temporary recovery was done by replacing the lot packing PC from CPF92 to CPF80 and validating RS232-to-USB converter use | IT / Communication / Scanner / RS232 / PC | Production restored / RS232-to-USB backup ongoing | [View detail](./2026/2026-05-04-cpf80-new-pc-cannot-scpf00080.md) |
| INC-2026-05-18-CPF81-GLUE-DOT-WEIGHT-UNSTABLE-EQCPF00081 | 2026-05-18 | CPF | EQCPF00081 / C10.5 | Glue dot weight was unstable and affected output production; replacing valve #18 by schedule did not solve the issue, replacing four more valves still did not stabilize dot weight, air pressure was within spec, and the final conclusion was that the scale was abnormal until calibration weight was used to set up the scale and the machine returned to normal | Process / Measurement / Scale / Valve | Recovered after scale setup and valve verification / Follow-up ongoing | [View detail](./2026/2026-05-18-cpf81-glue-dot-weight-unstable-eqcpf00081.md) |
| INC-2026-06-10-CPF80-GLUE-ON-BACK-SURFACE-OF-PANEL-EQCPF00080 | 2026-06-10 | CPF | EQCPF00080 / C10.5 | Glue leaked onto the center lift table because DL did not tighten the glue tube to the glue bottle securely when replacing the valve and did not check the table lift center after leakage; panels then passed through and glue stuck to the back surface of 18 panels | Human / Process / Valve / Glue leak / Inspection gap | Recovered after table cleaning / Checklist and training updated | [View detail](./2026/2026-06-10-cpf80-glue-on-back-surface-of-panel-eqcpf00080.md)
| INC-2021-11-19-WATERCLEAN-V21-FOREIGN-OBJECT-NOT-CLEANED-EQDIW00021 | 2021-11-19 | Water Clean | EQDIW00021 / SMT1 / C6.5-X1818Sm | Machine was reported as not cleaning foreign objects on PCB surface; lane 2 rail export jam and lane 3 mixing tank pump overload occurred in the same window, the machine stopped temporarily, but concentration, parameters, conveyor operation, and conveyor belt width checks were normal, and the final conclusion stated PCB input/output through the machine remained normal with no PCB effect | Process / Transfer / Utility / Investigation | No PCB impact confirmed / Monitoring | [View detail](./2021/2021-11-19-waterclean-v21-foreign-object-not-cleaned-eqdiw00021.md) |
| INC-2022-01-19-WATERCLEAN-V22-N600-OVERFLOW-EQDIW00022 | 2022-01-19 | Water Clean | EQDIW00022 / C6.5-X1818 Big-Sm | Machine overflowed N600 because the O-ring sealing between the pump chamber and the outside was damaged, causing N600 liquid to leak out from the pump motor | Utility / Mechanical / Pump / O-ring / Chemical leak | Recovered after O-ring replacement / Monthly PM checklist updated | [View detail](./2022/2022-01-19-waterclean-v22-n600-overflow-eqdiw00022.md) |
| INC-2022-02-20-WATERCLEAN-V21-LOADER-CARRIER-STACKED-EQDIW00021 | 2022-02-20 | Water Clean | Loader input SMT2 / EQDIW00021 / C6.5-X18189Big | Carrier stacked occurred at loader input because the magazine output sensor failed to detect the carrier out, so the next carrier was brought out by the machine and caused stacking; machine recovered after adjusting sensor light threshold, carrier detection distance, and reinstalling sensor position | Sensor / Transfer / Loader / Carrier stacking | Recovered after sensor adjustment / Weekly sensor check added | [View detail](./2022/2022-02-20-waterclean-v21-loader-carrier-stacked-eqdiw00021.md)
| INC-2022-09-06-WATERCLEAN-V22-LOADER-CARRIER-STACKED-EQDIW00022 | 2022-09-26 | Water Clean | Loader input SMT2 / EQDIW00022 / C8.5 Big | Carrier stacked occurred because the output sensor failed to detect the carrier out, so the next carrier was pushed out by the machine and caused stacking at loader input | Sensor / Transfer / Loader / Carrier stacking | Recovered after sensor sensitivity adjustment / Second sensor preventive action defined | [View detail](./2022/2022-09-06-waterclean-v22-loader-carrier-stacked-eqdiw00022.md) 
| INC-2022-09-26-WATERCLEAN-V22-WATER-PUMP-BEARING-DAMAGED-EQDIW00022 | 2022-09-26 | Water Clean | Water clean machine SMT2 / EQDIW00022 / C8.5 Small-Big | Water pump bearing was damaged on chamber #6; when starting the water pump, the pump was very noisy and could not run normally, and root cause analysis confirmed long operating time caused the bearing and motor shaft to be damaged | Mechanical / Utility / Pump / Bearing / Motor shaft | Production switched to SMT1 / Vendor maintenance arranged | [View detail](./2022/2022-09-26-waterclean-v22-water-pump-bearing-damaged-eqdiw00022.md)
| INC-2023-04-25-WATERCLEAN22-MISSING-C85SMALL-PANEL-EQDIW00022 | 2023-04-25 | Water Clean | Water clean #22 / EQDIW00022 / C8.5 Small | Missing C8.5 Small panel issue happened because a carrier entered the water clean machine without top cover; during water and air cleaning the panel dropped out of the carrier, while loader, conveyor, and pusher-position checks were normal | Process / Carrier / Handling / Water Clean | Production stopped to find dropped panel / Monitoring | [View detail](./2023/2023-04-25-waterclean22-missing-c85small-panel-eqdiw00022.md)
| INC-2023-05-22-WATERCLEAN22-DROP-C85SMALL-PANEL-EQDIW00022 | 2023-05-22 | Water Clean | Water clean #22 / EQDIW00022 / C8.5 Small | One C8.5 Small panel dropped out of the carrier because the carrier entered the water clean machine without top cover; during water and air cleaning the unsecured panel dropped out, while loader, conveyor, pusher position, and machine status were confirmed normal | Process / Carrier / Handling / Water Clean | Root cause confirmed / Sensor detect top cover action defined | [View detail](./2023/2023-05-22-waterclean22-drop-c85small-panel-eqdiw00022.md)
| INC-2023-09-20-OTMS-LOCK-UOP-AT-BAKING-CURING | 2023-09-20 | Baking / Curing | OTMS System / Baking 1 / Curing 5 / C8.5 Small-Big | OTMS system could not auto pass Baking and Curing stations after finishing process because the audit setting on object was modified on the OTMS server, which blocked auto pass function; PD then passed lots by Lot Packing while abnormal S/N still remained on OTMS, causing UOP lock of S/N at Baking 1 and Curing 5 | IT / System / OTMS / Traceability / UOP Lock | Recovered after OTMS restore / OCAP update and IT ownership defined | [View detail](./2023/2023-09-20-otms-lock-uop-at-baking-curing.md)
| INC-2025-03-26-WATERCLEAN-MOTOR-MIXING-PUMP-OVERLOAD-EQDIW00021 | 2025-03-26 | Water Clean | EQDIW00021 / SMT1 & SMT2 / C8.5 Big & Small | Motor mixing pump overload occurred because the mixing tank motor was overloaded and the machine could not run automatically; EQ repaired the mixing motor of the mixing tank, completed the mixing process, and restored solvent supply to station No.1 and station No.2 | Mechanical / Utility / Motor / Mixing pump | Recovered after mixing motor repair / Monitoring | [View detail](./2025/2025-03-26-water-clean-motor-mixing-pump-overload-eqdiw000021.md)
| INC-2026-01-13-DIW37-EXTERNAL-TANK-LEAKING-WATER-EQDIW00037 | 2026-01-13 | Water Clean | EQDIW00037 / C10.5 | External tank leaked water because the solenoid valve did not turn off, so water kept pumping into the tank until high-high water level alarm occurred; water level sensor was checked OK, solenoid valve was NG, and temporary recovery was done by adjusting the manual valve while waiting for vendor replacement | Utility / Solenoid valve / Water level / Leak | Temporarily recovered / Waiting vendor solenoid replacement | [View detail](./2026/2026-01-13-diw37-external-tank-leaking-water-eqdiw00037.md)
| INC-2026-03-04-WC38-RINSE2-TANK-OVER-TEMPERATURE-EQDIW00038 | 2026-03-04 | Water Clean | EQDIW00038 / Attis | Rinse 2 tank over-temperature alarm (100°C) occurred because the solid state relay (SSR) could not turn off after the temperature reached the 50°C setpoint, causing temperature to continue rising until machine auto stopped | Control / Utility / Heating / SSR | Recovered after SSR replacement and rewiring / Parameters reverified by MOI | [View detail](./2026/2026-03-04-wc38-rinse2-tank-over-temperature-eqdiw00038.md)
| INC-2026-05-04-WC37-RINSE2-TANK-HEATING-SOLID-ABNORMAL-EQDIW00037 | 2026-05-04 | Water Clean | EQDIW00037 / C10.5 | Rinse 2 tank over-temperature abnormal happened because output Y20 of PLC was short-circuited to 0V, continuously providing a signal that kept the solid state relay (SSR) ON even after the 50°C setpoint was reached, causing temperature to continue rising until machine auto stopped | Control / Electrical / Heating / PLC / SSR | Recovered after moving PLC output from Y20 to Y74 and updating program / Ongoing follow-up | [View detail](./2026/2026-05-04-wc37-rinse2-tank-heating-solid-abnormal-eqdiw00037.md)
| INC-2026-07-01-SPT58-SPUTTER-EMO-UNLOADER-SHUTDOWN-EQSPT00058 | 2026-07-01 | Sputter | EQSPT00058 / C10.5 | Machine triggered emergency alarm and shut down because EMO button at Unloader was pressed, activating safety interlock which immediately cut power and stopped all machine operations | Human / Safety / Interlock / EMO | Restarted machine, verified trays, ran test OK / Training and CCTV verification ongoing | [View detail](./2026/spt58-emo-unloader-shutdown.md)


---

## Notes
- Incidents listed here are based on validated issue history from the chat.
- Training-only knowledge should stay in `knowledge_db.md` and `troubleshooting.md`, not inside this incident register unless it became a real issue.

