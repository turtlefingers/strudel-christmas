# 크리스마스 샘플 묶음 (Strudel `samples()`용)

2026-12-20 크리스마스 라이브 코딩 워크샵에서 쓰는 소리 8개(파일 35개, 약 58MB)다. 모든 소리는 CC0다.

## 쓰는 법

strudel.cc 코드 맨 위에 한 줄을 적는다.

```js
samples('github:turtlefingers/strudel-xmas-samples')
```

- 이 한 줄은 이 저장소 `main` 브랜치 맨 위의 `strudel.json`을 읽는다.
- 주소는 작은따옴표로 쓴다.
- `strudel.json` 맨 위의 `_base`에 이 저장소의 raw 주소(`https://raw.githubusercontent.com/turtlefingers/strudel-xmas-samples/main/`)를 적었다. `_base`가 없으면 strudel.cc가 `…/main`과 파일 경로 사이에 `/`를 넣지 않아 모든 파일이 404가 된다(2026-12-20 strudel.cc에서 확인). 저장소 이름이나 브랜치를 바꾸면 이 값도 바꾼다.

```js
samples('github:turtlefingers/strudel-xmas-samples')
setcpm(72/2)

$: note("a2 - a2 -").sound("xmas_pizz")
$: chord("<[- Am - Bh7] [- Ao7 - G#o7]>").voicing().sound("xmas_pizz").gain(.7)
```

## 음높이

음이 있는 악기는 `strudel.json`에 파일마다 원래 음을 적었다(예: `"a3": "xmas_pizz/a3.wav"`). Strudel은 `note()`로 친 음과 가장 가까운 녹음을 골라 그만큼만 높이거나 낮춘다. 원래 음은 FFT로 기본음을 재서 정했다. 귀로는 확인하지 않았다.

| 소리 이름 | 내용 | 녹음된 음 |
| --- | --- | --- |
| `xmas_celesta` | 첼레스타(여리게 친 녹음) | C4–G#7, 12음 |
| `xmas_pizz` | 현악 합주 피치카토. C4 아래는 첼로, C4–B4는 비올라, C5부터는 바이올린 | C2–D6, 15음 |
| `xmas_choir_ooh` | 군중 합창 「우」. 앞의 무음을 잘라 두었다 | F3 하나 |

## 음높이가 없는 소리

`n` 번호나 `xmas_이름:번호`로 고른다. 번호는 파일 이름(`00`, `01`…)과 같다.

| 소리 이름 | 내용 |
| --- | --- |
| `xmas_hohoho` | 산타 웃음 2개 |
| `xmas_merryxmas` | 청중 「Merry Christmas」 |
| `xmas_kids` | `:0` 아이들 웃음, `:1` 선물 나누기 중 환호 |
| `xmas_horse` | 말발굽 |
| `xmas_glockgliss` | 글로켄슈필 글리산도 하나(5음 음계로 내려옴, 보통 빠르기) |

## 음량

말발굽을 뺀 모든 파일을 −18 LUFS(통합 음량) 안팎(−18.5에서 −17.4)에 맞췄다. 순간 최고치는 −1 dBTP를 넘지 않는다.

- 볼륨만 올려서는 −18에 닿지 않는 12개 파일(타격이 센 소리)은 리미터로 순간 최고치를 눌렀다. 리미터가 누른 양은 6 dB 아래다.
- 말발굽(`xmas_horse`)은 −18에 맞추려면 리미터가 약 26 dB를 눌러야 해서 볼륨만 맞춘 파일을 그대로 두었다. −34.9 LUFS로 다른 소리보다 17 dB쯤 작으니 `.gain()`을 크게 준다.

## 출처와 라이선스

모두 CC0 1.0이라 표기 의무는 없다. 감사의 뜻으로 출처를 적는다.

- VSCO 2 Community Edition(Versilian Studios, github.com/sgossner/VSCO-2-CE): 피치카토, 글로켄슈필 글리산도. 라이선스 원문 `licenses/VSCO-2-CE_LICENSE.txt`
- Sonatina Symphonic Orchestra Celeste(원본 Freesound stamperadam 팩 6166): 첼레스타
- Freesound 기여자: ShangusBurger(합창), canucklovingbrit(산타 웃음), tpwhere2014(Merry Christmas), FunWithSound·guyburns(아이들), swiftoid(말발굽)

파일마다의 원본 경로는 `_원본경로.tsv`에 있다.
