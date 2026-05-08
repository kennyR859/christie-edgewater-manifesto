# Edgewater Office Overview — Narration Scripts (3 langs)

> ElevenLabs voice 픽: **luxury, warm, authoritative**. Length ~45-60s each.
> Output → `audio/narration_{lang}.mp3` (next to overview HTML).

---

## EN — English

> **Voice 추천**: ElevenLabs `Charlotte` (warm British female, narrator) or `Adam` (deep American male, premium documentary).

```
Welcome to Christie's International Real Estate — the Edgewater office.

Located on the Hudson Riverfront, our team of thirty-three licensed agents serves Bergen and Hudson Counties from a four-thousand square foot space, just minutes from the Manhattan skyline.

Under the leadership of Patricia Lleras — our Broker Manager with eleven years of experience and a perfect five-star rating across thirty-eight verified reviews — and the regional oversight of Joseph Cubias, we specialize in luxury homes from three-hundred-thousand-dollar starter condominiums to one-point-four-million-dollar estates.

With over two hundred and fifty years of heritage, Christie's continues to define the world's most distinguished luxury market.

This is the Edgewater team.
```

---

## ES — Español

> **Voice 추천**: ElevenLabs `Cristina` (Spanish female, warm professional) or `Mateo` (Spanish male, smooth narrator).

```
Bienvenidos a Christie's International Real Estate — la oficina de Edgewater.

Ubicada en el frente del río Hudson, nuestro equipo de treinta y tres agentes licenciados atiende los condados de Bergen y Hudson desde un espacio de cuatro mil pies cuadrados, a minutos del horizonte de Manhattan.

Bajo el liderazgo de Patricia Lleras — nuestra Broker Manager con once años de experiencia y una calificación perfecta de cinco estrellas en treinta y ocho reseñas verificadas — y la supervisión regional de Joseph Cubias, nos especializamos en propiedades de lujo, desde condominios de trescientos mil dólares hasta residencias de un millón cuatrocientos mil.

Con más de doscientos cincuenta años de herencia, Christie's continúa definiendo el mercado de lujo más distinguido del mundo.

Este es el equipo de Edgewater.
```

---

## KR — 한국어

> **Voice 추천**: ElevenLabs Korean voice — `Yuna` (warm female) 또는 deep professional male. 톤 = 차분, 럭셔리, 다큐멘터리.

```
크리스티 인터내셔널 리얼 에스테이트 — 엣지워터 오피스에 오신 것을 환영합니다.

허드슨 리버프론트에 자리한 4,000 제곱피트 공간에서, 33명의 라이선스 에이전트가 버겐과 허드슨 카운티를 모십니다. 맨해튼 스카이라인까지 단 몇 분.

11년 경력과 38건의 검증된 후기에서 5점 만점을 받은 브로커 매니저 패트리샤 레라스의 리더십, 그리고 조셉 쿠비아스 리저널 부사장의 감독 아래, 30만 달러대 콘도부터 140만 달러 럭셔리 주거까지 폭넓게 커버합니다.

250년 이상의 유산을 자랑하는 크리스티는 오늘도 세계 최고급 시장의 기준을 새로 씁니다.

엣지워터 팀입니다.
```

---

## BGM — Luxury Cinematic

> **추천**: ElevenLabs Music API 또는 Stable Audio Open 1.0 으로 생성.
>
> Prompt: *"Soft cinematic piano with subtle strings and ambient pad. Slow 60 BPM. Luxury real estate brand tone. Warm, refined, restrained. No drums. 90-second loop, fade in / fade out."*
>
> Output → `audio/bgm_luxury.mp3` (looped on page).
> Volume → 18% (script default).

---

## 출력 위치

```
05_newtonrealty/projects/christie-edgewater-intel/
├─ edgewater-overview.html       ← 메인 (3 lang tab + audio player)
├─ narration-scripts.md          ← 이 파일
└─ audio/
   ├─ narration_en.mp3
   ├─ narration_es.mp3
   ├─ narration_kr.mp3
   └─ bgm_luxury.mp3
```

생성 완료되면 HTML 의 `audioMap` + `bgmFile` 경로 그대로 매칭 — 파일만 박으면 즉시 재생됨.
