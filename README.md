# 描红 Character Tracing

Stroke-by-stroke character tracing for **Integrated Chinese Lessons 1–20**.
Students trace each character with a finger or the mouse; correct strokes ink in, a wrong
stroke order flashes the next stroke in gold. Every finished character drops into a
Chinese-style 百宝箱 treasure box.

**Ms. Zhu's Mandarin Classroom · 祝老師** · Arroyo High School, San Lorenzo USD

## How students use it
1. Pick a lesson and dialogue from the menu.
2. The word, its pinyin and English sit above the box, with the character being traced marked in red.
3. Trace inside the big red grid box. **👀 看一遍** animates the character, **💡 提示** flashes the next
   stroke, **↺ 重写** starts the character over, **跳过** moves on.
4. Finishing a character stamps the red seal and adds it to **🧧 百宝箱**, which keeps counting
   (a character traced again shows ×2, ×3 …).
5. At the end of the dialogue: **再练一次 Practice again** or **结束 End**.

A link like `…/#L9d1` opens straight into one dialogue with no menu.

## Files
- `index.html` — the activity, the character lists, all the logic
- `hanzi-writer.min.js` — HanziWriter 3.7.0 (MIT)
- `strokes.json` — stroke paths for the 634 characters used in L1–20, from
  [hanzi-writer-data](https://github.com/chanind/hanzi-writer-data) (data derived from
  Make Me a Hanzi / Arphic fonts, Arphic Public License)

Everything is local — no CDN, so it works on a locked-down school network.

## Publish on GitHub Pages
1. Push this folder to a **public** repository (all three files together).
2. **Settings → Pages →** Source: *Deploy from a branch*, Branch: **main**, Folder: **/ (root)**.
