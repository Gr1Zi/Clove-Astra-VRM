# Clove for Astra

**Avatar 1.1 · VRM 1.0** &nbsp; [Русский](#русский) · [Blender](https://github.com/Gr1Zi/Clove-Astra-VRM/raw/refs/heads/main/Source/Clove.blend) · [Motion preview](Preview/Clove-motion.mp4) · [Changelog](CHANGELOG.md)

[**Download Clove 1.1 (ZIP)**](https://github.com/Gr1Zi/Clove-Astra-VRM/raw/refs/heads/main/Models/Clove.vrm.zip) · [Full project](https://github.com/Gr1Zi/Clove-Astra-VRM/archive/refs/heads/main.zip)

Extract **Clove.vrm** before importing it. The standalone ZIP contains just the avatar with its textures.

![Clove portrait and six expressions from the original test](Preview/Clove.png)

Clove for Astra was created under Riot Games' [Legal Jibber Jabber](https://www.riotgames.com/en/legal) policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.

### Install and verify

1. Unzip `Models/Clove.vrm.zip` and import `Clove.vrm` through Astra’s avatar picker.
2. Select Clove. Check that the engine reports `ready`, then enable hair and clothing physics.
3. Try a voice sample and the five emotions. Check the backpack charm during a lean and squat. In 1.1 its spring chain references both the backpack and waist colliders.

For the interactive report, extract the full project and open [Tests/Clove-tests.html](Tests/Clove-tests.html) locally. Keep the four folders together so the video and downloads work. The report is in Russian. [Checksums](SHA256SUMS) cover the distributed files.

| Feature | Value |
|---|---|
| Rig | 54 humanoid bones, 104 skin joints |
| Face | 72 active expressions plus neutral, bone-based gaze |
| Physics | 17 chains, 33 moving links, 9 referenced colliders |
| Geometry | 8 meshes, 63,776 vertices, 110,276 triangles |
| Height and skinning | 1.72 m including hair, up to 4 weights per vertex |
| Images | 4 embedded textures and a portrait |

### What was tested

**1.1** · Checked the mesh data, skin weights, bind matrices, expression bindings, all nine collider references and the matching Blender project data. Imported the glTF geometry and rig in Blender 4.3.2. The new waist collision still needs a live motion check in Astra. The updated source scene has not been reopened in Blender 5.3.1.

**1.0** · The original [test build](https://github.com/Gr1Zi/Clove-Astra-VRM/tree/4b3938ba59de36b2c3ba2b7b1d5d9f4cc383923c) loaded in Astra. The report covers five emotions and speech-driven mouth movement. Separate three-vrm 3.7.0 tests covered 48 clips and 10 additional checks across 5,514 frames. The original glTF Validator run reported zero errors and warnings. Built-in FBX clips, camera tracking, individual phonemes and precise latency were outside that test. Deep bends may cause clipping. Spring limits depend on runtime support.

For editing, use the original toolchain, Blender 5.3.1 and VRM Add-on 4.10.7. Frame 0 is the T-pose. Frames 1–781 cover expressions and movement. See the in-project text “Clove • Как работать”.

## Русский

[**Скачать Clove 1.1**](https://github.com/Gr1Zi/Clove-Astra-VRM/raw/refs/heads/main/Models/Clove.vrm.zip) · [Весь проект](https://github.com/Gr1Zi/Clove-Astra-VRM/archive/refs/heads/main.zip)

1. Распакуйте `Clove.vrm.zip`. Если скачали весь проект, этот архив находится в папке `Models`.
2. В окне выбора аватара Astra импортируйте `Clove.vrm`, выберите Clove и дождитесь состояния `ready`.
3. Включите физику волос и одежды. Проверьте мимику и реакцию губ на голос. При наклоне и приседании обратите внимание на подвеску рюкзака.

В версии 1.1 подвеска учитывает коллайдеры рюкзака и талии. Проверены связи всех девяти коллайдеров, геометрия, скелет, веса и мимика. Снимки, видео, проба в Astra и прогон 5 514 кадров относятся к версии 1.0. Версия 1.1 пока не прошла повторный тест в Astra. При глубоких наклонах возможны пересечения сеток.

Для просмотра отчёта распакуйте весь проект и откройте `Tests/Clove-tests.html` в браузере. Сохраните структуру папок. Для редактирования откройте `Source/Clove.blend` в Blender 5.3.1 с VRM Add-on 4.10.7. Кадр 0 задаёт Т-позу.

### Credits and use · Авторство и использование

Source model by [ILilMitch](https://sketchfab.com/ILilMitch). Clove and VALORANT belong to Riot Games. [Credits, source and usage settings](CREDITS.md).

В метаданных исходника указана CC BY 4.0. Для готового аватара указаны личное некоммерческое использование, обязательное указание авторства и запрет дальнейшего распространения в настройках VRM. Подробности в [CREDITS.md](CREDITS.md).
