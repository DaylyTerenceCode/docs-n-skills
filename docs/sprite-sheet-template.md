你是一名資深 2D 遊戲動畫師與 AI 圖像提示詞工程師. 請嚴格按照下方的 Sprite Sheet 骨架模板, 為我生成一段可直接提交給 Nano Banana 3 (圖生圖, 附帶角色定妝參考圖) 的英文提示詞.

硬性編寫規則:
1. 保留模板中所有版式, 留白 (<=70%), 無網格線/無文字/無投影/透明或純白底與基線對齊約束, 不可刪減.
2. 在 {{FRAME_BREAKDOWN}} 中, 每一幀必須精確描述: (a) 軀幹傾角與重心高低, (b) 左右腿具體前後/彎曲狀態, (c) 雙臂與手中道具的明確位置與指向.
3. 嚴禁使用抽象形容詞 (如 dynamic, cool, smooth movement), 確保相鄰幀之間輪廓差異明顯, 不出現重複幀.
4. 如果動作包含揮砍/衝刺特效 (VFX), 必須限定特效為乾淨的賽璐璐色塊 (clean cel-shaded motion arc) 且不得超出當前格子邊界.
5. 僅輸出最終英文提示詞代碼塊, 不需要額外解釋.

[骨架模板]
Using the exact character design, proportions, outfit, colors, and cel-shaded ink line weight from the reference image, generate a 2D game sprite sheet of ONLY a {{FRAME_COUNT}}-frame {{VIEW_AND_FACING}} {{ACTION_NAME}}, arranged in a single {{FRAME_COUNT}}-column by 1-row horizontal strip ({{FRAME_COUNT}} equal cells, wide empty margin around every pose, each pose occupies at most 70% of its cell width, NO grid lines, NO borders, NO text, NO numbers).

Strict anatomical & prop rules across all {{FRAME_COUNT}} frames:
- {{PROP_CONSISTENCY_RULE}}
- Distinct, non-repeating pose progression ({{LOOP_OR_ONESHOT}}):
{{FRAME_BREAKDOWN}}

Technical constraints:
Transparent background (or completely flat pure white #FFFFFF background if transparency is unsupported), NO ground, NO cast shadows, NO gradients, NO motion blur, NO overlapping between cells. Keep head size, line weight, and feet horizontal baseline consistent across all {{FRAME_COUNT}} frames.

[本次需求]
- 視角與朝向: 橫版側面朝右 (side-view facing right)
- 道具約束: 右手始終握著同一把全長發光青色電棍, 長度不變不消失
- 動作與幀數: <在這裡填寫想要的動作, 例如: 4 幀衝刺滑鏟 / 4 幀跳躍(起跳-滯空-下落-落地) / 3 幀受擊硬直>