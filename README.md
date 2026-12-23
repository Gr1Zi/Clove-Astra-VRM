# Clove — Astra VRM

Unofficial fan-made adaptation of Clove from VALORANT for Astra, using VRM 1.0.

![Clove preview](Preview/Clove.png)

## Downloads

| Asset | Link |
|---|---|
| VRM avatar | [Download Clove.vrm](https://github.com/Gr1Zi/Clove-Astra-VRM/raw/main/Models/Clove.vrm) |
| Blender project | [Download Clove.blend](https://github.com/Gr1Zi/Clove-Astra-VRM/raw/main/Source/Clove.blend) |
| Motion demonstration | [Video](Preview/Clove-motion.mp4) |
| Interactive QA report | [Download HTML](https://github.com/Gr1Zi/Clove-Astra-VRM/raw/main/Tests/Clove-tests.html) |
| Complete package | [ZIP](https://github.com/Gr1Zi/Clove-Astra-VRM/archive/refs/heads/main.zip) |

## Specifications

| Parameter | Value |
|---|---|
| Format | VRM 1.0 |
| Humanoid bones | 54 |
| Active expressions | 72 |
| Spring bone chains | 17 (33 movable links, 9 colliders) |
| Vertices / triangles | 63,776 / 110,276 |
| Meshes | 8 |
| Height | 1.72 m |
| Skin weights | Up to 4 per vertex |
| Textures | Embedded |
| Authoring | Blender 5.3.1, VRM Add-on 4.10.7 |

## Astra compatibility

According to the supplied QA report dated 23 December 2026, the final VRM was installed in Astra, selected as the active avatar and loaded with engine status ready. The installed file was verified byte-for-byte against the final build. Five basic emotions and speech-driven mouth movement were tested in Astra. Hair and clothing physics were enabled. The normal animation settings were restored after testing.

Independent three-vrm 3.7.0 testing covered 48 local animation clips plus 10 additional tests, totaling 5,514 frames; no invalid bone matrix values were reported. glTF Validator reported zero errors and zero warnings. VRM extensions were additionally schema-checked.

Limitations: exact phoneme synchronization, camera face tracking and latency were not tested. Deep bends may cause local mesh intersections; spring bone limits depend on runtime support. Built-in FBX animations were not included in the 48-clip test.

## Installation

Download Clove.vrm and import it using Astra's avatar installation interface, then select Clove and check that the engine is ready. Enable physics and configure animation settings as desired. For editing, open Clove.blend in Blender with the VRM Add-on. Open the downloaded HTML report locally; it contains the detailed test results.

Reported SHA-256:
`f688e3a7c4abe895285d699b305d1b9aacc75adfcaff76a46ba2bd5756c40d92`

## Русский

Неофициальная адаптация персонажа Clove из VALORANT для Astra. Модель VRM 1.0 содержит 54 кости Humanoid, 72 активных выражения, 17 цепочек физики и встроенные текстуры.

По отчёту от 23 декабря 2026 года модель успешно установлена в Astra: движок ready, проверены пять эмоций, реакция губ на речь и физика волос и одежды. Отдельно выполнен прогон 5 514 кадров в three-vrm. Валидатор glTF: 0 ошибок и 0 предупреждений. Точное совпадение фонем и отслеживание лица камерой не проверялись; возможны локальные пересечения сеток.

Для установки скачайте VRM, импортируйте его через интерфейс аватаров Astra и выберите Clove. Для редактирования используйте Blender. Подробный отчёт доступен в [Tests](Tests/Clove-tests.html).

## Credits

Original model: **Clove | Valorant** by **ILilMitch**, Sketchfab, CC BY 4.0 according to source GLB metadata. Character and VALORANT belong to Riot Games. See [CREDITS.md](CREDITS.md). Not affiliated with or endorsed by Riot Games.
