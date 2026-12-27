# 🎨 블록 대시 레이스 — 맵 이미지 만들기 (ChatGPT 프롬프트)

맵을 더 그럴듯하게 꾸미는 데 쓸 그림(텍스처) 목록이에요.
아래 **영어 프롬프트**를 ChatGPT(이미지 만들기)에 그대로 붙여 넣으면 돼요. 영어로 넣어야 결과가 더 고르게 나와요.

## 사용 방법

1. ChatGPT에서 새 대화를 열고, 맨 먼저 **[공통 스타일]**을 붙여 넣어요.
2. 그다음 그림마다 프롬프트를 **하나씩** 붙여 넣어요. 한 번에 한 장씩 만드는 게 좋아요.
3. 마음에 드는 그림을 받으면 **파일 이름**을 표에 적힌 대로 바꿔요. 예: `school_floor_math.png`
4. 이 대화창에 그림을 올려 주세요. Claude가 512~1024px로 줄이고 압축해서 `img/school/` 폴더에 넣고, 그 맵을 고를 때만 불러오게 연결해요.

> ⚠️ 그림 안에 **글자를 넣지 마세요.** AI가 그리는 한글은 잘 깨져요. 교시 이름이나 "과학실" 같은 표지판 글씨는 게임이 직접 써요.
> ⚠️ 바닥·벽 그림은 **이어 붙여도 이음새가 안 보이게(seamless)** 만들어야 해요. 프롬프트에 이미 넣어 두었어요.

---

## [공통 스타일] — 대화 맨 처음에 한 번 붙여 넣기

```
For every image in this conversation, use this style: a bright, cute, blocky toy-like 3D game texture for a children's party racing game called "Block Dash Race". Chunky shapes, soft flat shading, clean edges, saturated but friendly pastel colors, slightly glossy plastic/wood toy feel. No text, no letters, no numbers that form words, no logos, no characters, no people, no watermark. Square 1024x1024 image unless I say otherwise.
```

---

## 🏫 지각 대소동 (학교 맵) — 우선 만들 그림

| # | 파일 이름 | 쓰는 곳 |
|---|---|---|
| 1 | `school_floor_math.png` | 1교시 수학 바닥 |
| 2 | `school_floor_science.png` | 2교시 과학 바닥 |
| 3 | `school_floor_gym.png` | 3교시 체육관 바닥 |
| 4 | `school_floor_music.png` | 4교시 음악·미술 바닥 |
| 5 | `school_floor_lunch.png` | 급식실 바닥 |
| 6 | `school_floor_hall.png` | 쉬는 시간 복도·청소 시간 바닥 |
| 7 | `school_wall_hall.png` | 복도 벽(창문·게시판) |
| 8 | `school_wall_science.png` | 과학실 벽 |
| 9 | `school_wall_music.png` | 음악·미술실 벽 |
| 10 | `school_wall_lunch.png` | 급식실 벽 |
| 11 | `school_door.png` | 계단 갈림길 문 3개 |
| 12 | `school_facade.png` | 바깥에서 보이는 학교 건물 |

### 1. 수학 바닥 `school_floor_math.png`
```
Seamless tileable top-down floor texture for a math classroom: light blue graph-paper grid printed on smooth vinyl tiles, with scattered large playful math symbols (plus, minus, multiply, divide, equals) in soft blue and yellow, a few toy-like wooden ruler and triangle shapes printed flat on the floor. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

### 2. 과학 바닥 `school_floor_science.png`
```
Seamless tileable top-down floor texture for a science lab: clean white and mint-green square lab tiles with thin grey grout, a few cute flat icons of bubbling flasks, atoms and magnets printed subtly on some tiles, tiny colorful liquid spill stains. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

### 3. 체육관 바닥 `school_floor_gym.png`
```
Seamless tileable top-down texture of a school gymnasium floor: warm honey-colored wooden planks running vertically, glossy varnish, with painted court lines in white, red and blue (straight segments and part of a circle) that continue across the tile edges. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

### 4. 음악·미술 바닥 `school_floor_music.png`
```
Seamless tileable top-down floor texture for a music and art room: light wooden floor with colorful paint splatters (red, yellow, blue, green) and faint printed music staff lines with a few musical notes winding across it. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

### 5. 급식실 바닥 `school_floor_lunch.png`
```
Seamless tileable top-down floor texture for a school cafeteria: big checkerboard vinyl tiles in cream and light green, slightly glossy, with a couple of tiny cute crumbs and a small spilled milk drop. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

### 6. 복도 바닥 `school_floor_hall.png`
```
Seamless tileable top-down floor texture for an elementary school hallway: polished light-brown wooden parquet planks with a soft shine, a faint yellow safety line along one side. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

### 7. 복도 벽 `school_wall_hall.png`
```
Seamless horizontally tileable flat front-view texture of an elementary school hallway wall: cream upper wall with one large wooden-framed window showing blue sky, a cork bulletin board with blank colorful paper notes and children's crayon drawings (no text), and a mint-green lower wainscot panel with a wooden handrail. Straight-on orthographic view, evenly lit, left and right edges must tile perfectly.
```

### 8. 과학실 벽 `school_wall_science.png`
```
Seamless horizontally tileable flat front-view texture of a science classroom wall: pale blue wall with wooden shelves holding colorful glass flasks, beakers and a small globe, a blank periodic-table-like grid of colored squares (no letters), and white lower cabinets. Straight-on orthographic view, evenly lit, left and right edges must tile perfectly.
```

### 9. 음악·미술실 벽 `school_wall_music.png`
```
Seamless horizontally tileable flat front-view texture of a music and art room wall: soft pink wall with a wavy band of musical notes, a row of hanging toy instruments (small guitar, tambourine, recorder), and framed children's paintings of suns and flowers (no text), light wood lower panel. Straight-on orthographic view, evenly lit, left and right edges must tile perfectly.
```

### 10. 급식실 벽 `school_wall_lunch.png`
```
Seamless horizontally tileable flat front-view texture of a school cafeteria wall: warm orange-yellow wall with a stainless steel serving counter along the bottom, cute flat illustrations of vegetables (cabbage, tomato, carrot, broccoli) and a rice bowl painted as a mural (no text). Straight-on orthographic view, evenly lit, left and right edges must tile perfectly.
```

### 11. 갈림길 문 `school_door.png`
```
Front view of a single cute elementary school classroom sliding door, filling the whole image: light wooden frame, mint-green door panel, a small square window in the upper half showing a dim hallway, a round silver handle. Straight-on orthographic view, evenly lit, no text, no sign on the door.
```

### 12. 학교 건물 `school_facade.png`
```
Seamless horizontally tileable front view of a cheerful three-story elementary school building facade: cream-colored walls with orange-brick accents, rows of identical windows with light blue glass and white frames, a green trim line between floors. Straight-on orthographic view, no perspective, evenly lit, no text, no clock, no people, left and right edges must tile perfectly. Aspect ratio 2:1 (wide).
```

---

## 🎈 있으면 더 좋은 장식 그림 (학교 맵)

| # | 파일 이름 | 쓰는 곳 |
|---|---|---|
| 13 | `school_chalkboard.png` | 결승 교실 칠판 |
| 14 | `school_poster_kids.png` | 복도 벽 포스터 |
| 15 | `school_sky.png` | 학교 맵 하늘 배경 |

### 13. 칠판 `school_chalkboard.png`
```
Front view of a classroom green chalkboard filling the image, wooden frame and chalk tray, with cute chalk doodles of a smiling sun, stars, a flower, a rocket and a few swirls (no letters, no numbers). Straight-on orthographic view, evenly lit. Aspect ratio 2:1 (wide).
```

### 14. 복도 포스터 `school_poster_kids.png`
```
A cheerful children's crayon-style poster on paper with rounded corners: a big rainbow, a running cartoon sneaker, stars and hearts, bright crayon textures, white paper background (no text). Straight-on view, evenly lit. Aspect ratio 3:4 (tall).
```

### 15. 하늘 배경 `school_sky.png`
```
Seamless horizontally tileable wide panoramic sky background for a cute toy racing game: soft gradient from bright blue at top to warm pale yellow near the horizon, fluffy rounded cartoon clouds and a few tiny birds, low green rolling hills with round blocky trees along the bottom edge. No buildings, no text. Aspect ratio 4:1 (very wide), left and right edges must tile perfectly.
```

---

## 👻 고스트 하우스 · ☁️ 스카이러닝 (선택)

| # | 파일 이름 | 쓰는 곳 |
|---|---|---|
| 16 | `ghost_floor.png` | 유령의 성 마룻바닥 |
| 17 | `ghost_wall.png` | 유령의 성 벽지 |
| 18 | `ghost_roof.png` | 옥상 지붕 기와 |
| 19 | `sky_floor.png` | 하늘 코스 바닥 |

### 16. 유령의 성 바닥 `ghost_floor.png`
```
Seamless tileable top-down floor texture for a cute (not scary) haunted mansion: dark purple-brown wooden planks with soft glowing cracks in teal, small cobweb corners and a few tiny cute ghost-shaped stains. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

### 17. 유령의 성 벽 `ghost_wall.png`
```
Seamless horizontally tileable flat front-view texture of a cute haunted mansion wall: deep violet damask wallpaper with friendly cartoon ghost silhouettes, a crooked empty picture frame, a candle sconce with a teal flame, dark wood lower panel. Straight-on orthographic view, evenly lit, left and right edges must tile perfectly. Cute and playful, not scary.
```

### 18. 옥상 지붕 `ghost_roof.png`
```
Seamless tileable top-down texture of chunky toy-like roof shingles in dark slate blue and purple, slightly uneven rows, a little moss, moonlit soft highlights. Orthographic, viewed straight from above, evenly lit, edges must tile perfectly.
```

### 19. 하늘 코스 바닥 `sky_floor.png`
```
Seamless tileable top-down texture of a candy-colored floating sky race track: soft pastel rainbow stripes running vertically with tiny white star sparkles and fluffy cloud puffs along the edges. Orthographic, viewed straight from above, evenly lit, no shadows, edges must tile perfectly.
```

---

## 그림을 받은 다음

- 한 번에 몇 장씩 이 대화창에 올려 주시면 돼요. 전부 한꺼번에 하지 않아도 괜찮아요.
- 마음에 안 드는 그림은 ChatGPT에 "더 밝게", "선을 더 굵게", "가장자리가 이어지게 다시" 처럼 말해서 고치면 돼요.
- 그림을 넣어도 게임 동작(장애물·판정)은 그대로이고, 보이는 모습만 바뀌어요.
