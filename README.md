# Workload Validation Loop · 訓練程式驗證迴圈

*Han Yu (Heidi) Wang · December 7, 2026, updated December 10, 2026 · 王涵宇 · 2026年12月7日，12月10日更新*

**English** · [中文](#中文)

A system that checks every change to AI training code before anyone trusts it.
When something breaks, it finds the change responsible, shows where in the
model it went wrong, proves a fix works, and asks a person when the evidence
isn't solid. The full code is in a private repository; this page shows only
what it does, the results and the limits.

![How it works](images/flow.png)

## Watch it run

[![A real run: checks fail, the culprit commits are found, fixes are verified, and noise is escalated to a person](images/demo.gif)](https://drive.google.com/file/d/11Tm5bqkH4M3cnZpaPzrSLGBO9NbfQCn1/view)

**[▶ Watch the real run (2:32)](https://drive.google.com/file/d/11Tm5bqkH4M3cnZpaPzrSLGBO9NbfQCn1/view)**: unedited, at commit 0607089 on a CPU. It finds each culprit commit, verifies the fixes, escalates random noise to a person, replays 5 of 5 saved cases, and passes its tests. Sped up in the preview above.

## What it does

- **Cheap checks first.** Correctness checks that take seconds run first. If
  one fails, the slower checks are skipped, because the answer is already known.
- **Fair speed testing.** Old and new code take turns being timed. A slowdown
  only counts if the whole 95% confidence interval is past +5%. Otherwise the
  result is "inconclusive", and it collects more samples instead of guessing.
- **An investigator.** It reproduces the failure, finds the responsible commit,
  re-checks that boundary before blaming it, and finds the first part of the
  model where the numbers go wrong. Then it reverts the change and re-runs the
  check to prove the fix.
- **An AI-agent layer with a gate.** The same steps are tools an AI agent can
  use. The system refuses any "fixed it" claim unless a re-run actually passed
  for that exact fix.
- **Every failure becomes a test.** Each case is saved and replayed, so a
  future version can't quietly forget an old lesson.

## Results

![Speed test results](images/speed.png)

*The "small extra op" case costs about 5%, right on the line, so its speed verdict can vary between runs. A close call is now re-timed in a second, independent session, and if the two disagree the answer is "inconclusive", never a pass on one run and a fail on the next.*

| Planted problem | What the system reported |
|---|---|
| Loss not divided across gradient accumulation | Forward pass identical, every gradient **exactly 2.000×** too large. Found the commit and verified the fix |
| Wrong attention scale | First wrong output at the attention layer of block 0. Found and fixed |
| Two separate slowdowns behind one failure (1.44×) | Fixed the first, saw the check still failing, searched again and found the second |
| Random noise added to an output | Found the commit, but **escalated to a person**, because a revert doesn't explain randomness |

- 5 of 5 saved cases solved on replay. 12 of 12 tests pass.
- **It caught one of my own mistakes.** I had labeled one change "harmless", and
  the speed test showed it was about 16–20% slower. It was right.

## Limits

- Runs on one CPU with a tiny 2-layer model, not on GPUs or at large scale.
- I planted the bugs myself, with an answer key used only for scoring.
- The AI-agent version that calls Claude is written but hasn't been run with a
  real API key yet. The tested version follows a fixed set of rules.
- A bug that appears, disappears and reappears across commits is escalated to a
  person, not solved.

---

## 中文

一個在大家信任之前，先檢查每一次AI訓練程式修改的系統。出問題時，它會找出是哪一次修改造成的，指出模型裡從哪裡開始算錯，證明修正有效；證據不夠時，就交給人判斷。完整程式碼放在私人儲存庫，這一頁只說明它做什麼、結果和限制。

![運作流程](images/flow.png)

## 看它實際運作

[![實際執行：檢查失敗、找出出錯的提交、驗證修正，雜訊交給人判斷](images/demo.gif)](https://drive.google.com/file/d/11Tm5bqkH4M3cnZpaPzrSLGBO9NbfQCn1/view)

**[▶ 觀看實際執行影片（2:32）](https://drive.google.com/file/d/11Tm5bqkH4M3cnZpaPzrSLGBO9NbfQCn1/view)**：未剪輯，在 CPU 上執行 commit 0607089。它找出每個出錯的提交、驗證修正、把隨機雜訊交給人判斷、重播 5 個存下的案例全部通過，測試也全部通過。上方預覽為加速版。

## 它做什麼

- **先做便宜的檢查。** 幾秒鐘就能做完的正確性檢查先跑。只要有一項沒過，就跳過比較慢的檢查，因為答案已經知道了。
- **公平的速度測試。** 新舊程式輪流計時。只有整個95%信賴區間都超過+5%，才算真的變慢；否則判定「無法確定」，再多收集一些樣本，不亂猜。
- **調查員。** 它會重現錯誤、找出造成問題的那次提交，怪罪之前先再確認一次，並找出模型裡第一個算錯的地方。接著撤回那次修改，重新檢查，證明修好了。
- **有把關的AI代理。** 同樣的步驟也是AI代理可以使用的工具。除非重新檢查真的通過，系統不接受任何「我修好了」的說法。
- **每個錯誤都變成考題。** 每個案例都會存下來重播，以後的版本不會悄悄忘記學過的教訓。

## 結果

![速度測試結果](images/speed.png)

*「多一個小運算」的案例大約慢5%，剛好在線上，所以每次跑的速度判定可能不同。現在遇到接近門檻的情況，會用第二次獨立計時再確認；兩次不一致就判定「無法確定」，不會這次通過、下次失敗。*

| 藏進去的問題 | 系統的報告 |
|---|---|
| 梯度累積時損失沒有除以步數 | 前向計算完全一樣，每個梯度都**剛好大了2.000倍**。找到那次提交，修正也驗證通過 |
| 注意力的縮放錯誤 | 第0層的注意力是第一個算錯的地方。找到並修好 |
| 一個速度問題背後其實有兩次變慢（1.44倍） | 修好第一個後發現還沒過，再找一次，找到第二個 |
| 輸出被加了隨機雜訊 | 找到那次提交，但**交給人處理**，因為撤回不能解釋隨機性 |

- 重播5個案例，5個都解出來。12項測試全部通過。
- **它抓到了我自己的錯。** 我把某次修改標成「無害」，速度測試卻顯示它慢了約16–20%。它是對的。

## 限制

- 在一台電腦的CPU上、用一個很小的兩層模型執行，不是GPU，也不是大規模。
- 錯誤是我自己藏的，答案只用來評分。
- 呼叫Claude的AI代理版本已經寫好，但還沒用真正的API金鑰跑過。測試過的版本是照固定規則運作。
- 如果錯誤在不同提交之間時有時無，系統會交給人處理，不會自己解決。

---

© 2026 Han Yu (Heidi) Wang 王涵宇. Text and images: CC BY 4.0 (see LICENSE). 文字與圖片採用 CC BY 4.0 授權。
