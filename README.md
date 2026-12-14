# COBBLEVERSE Quest Viewer (KR)

Web viewer for the COBBLEVERSE modpack's FTB Quests book. It shows the chapters like the in-game screen, in Korean or English (한/EN button in the top bar).

> **출처:** 이 뷰어는 [Ryongen](https://github.com/Ryongen)님의 [CTE2-Quest-Viewer](https://github.com/Ryongen/CTE2-Quest-Viewer)를 바탕으로 만들었습니다. 뷰어 본체와 퀘스트 데이터 추출 도구는 원작자의 작업이고, 여기서는 코블버스(FTB Quests 1.21, 코블몬 과제)에 맞게 고치고 한국어/영어 전환을 더했습니다.
>
> Based on [CTE2-Quest-Viewer](https://github.com/Ryongen/CTE2-Quest-Viewer) by [Ryongen](https://github.com/Ryongen), adapted to COBBLEVERSE (FTB Quests 1.21, Cobblemon tasks) with a Korean/English toggle.

## Updating

```
python tools/sync.py --instance "<path to the instance folder>"
python tools/build.py
```

Then push. `sync.py` copies the quests (text is in `quests/lang/en_us.snbt` and `ko_kr.snbt`), renders item icons from the mods, copies Pokémon sprites from the instance's `cobbledex-sprites` folder, and takes English and Korean names from the game's lang files and enabled resource packs. It needs Pillow. GitHub Actions runs `build.py` on push to `main` and deploys to GitHub Pages.
