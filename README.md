# 🎅 산타의 선물 배달 · 크리스마스 복습 보드게임

모둠별로 주사위를 굴리고, 칸에 숨겨진 문제와 효과를 풀어 가며 산꼭대기 산타 마을까지 먼저 가는 3D 보드게임입니다.
교사 화면 1대가 게임을 진행하고, 모둠 대표 기기(태블릿·폰·노트북)는 방 코드로 들어옵니다.

## 폴더 구성

```
index.html            게임 전체 (교사 화면 · 모둠 화면 · 메인 화면)
config.js             Supabase 연결 정보 (URL, anon 키)
supabase/schema.sql   Supabase에 한 번 실행할 SQL
```

빌드 과정이 없는 정적 사이트라서 Vercel에 그대로 올리면 됩니다.

## 배포 순서

### 1. Supabase
1. [supabase.com](https://supabase.com)에서 새 프로젝트를 만듭니다.
2. 왼쪽 메뉴 **SQL Editor**에서 `supabase/schema.sql`의 내용을 전부 붙여넣고 **Run**을 누릅니다.
3. **Project Settings → API**(또는 API Keys)에서 아래 두 값을 복사합니다.
   - Project URL
   - `anon` `public` 키 (새 프로젝트라면 `sb_publishable_...` 키)
4. `config.js`를 열어 두 값을 붙여넣습니다.

```js
window.SANTA_CONFIG = {
  SUPABASE_URL: 'https://xxxxxxxx.supabase.co',
  SUPABASE_ANON_KEY: 'eyJhbGciOi...',
};
```

> anon(public) 키는 브라우저에 공개하도록 만들어진 키라 GitHub에 올려도 됩니다. **service_role / secret 키는 절대 넣지 마세요.**

### 2. GitHub
1. 새 저장소를 만듭니다 (예: `santa-board-game`).
2. 이 폴더의 파일을 그대로 올립니다 (웹에서 "Add file → Upload files" 또는 `git push`).

### 3. Vercel
1. [vercel.com](https://vercel.com) → **Add New → Project** → 방금 만든 GitHub 저장소를 Import 합니다.
2. Framework Preset은 **Other**, Build Command와 Output Directory는 비워 둡니다.
3. **Deploy**를 누릅니다. 이후로는 GitHub에 올릴 때마다 자동으로 다시 배포됩니다.

## 수업에서 쓰는 방법

| 누가 | 주소 |
|---|---|
| 교사 | `https://내프로젝트.vercel.app/#teacher` |
| 학생 | `https://내프로젝트.vercel.app` → **모둠으로 참여** → 방 코드 입력 (또는 교사 화면의 QR 촬영) |

1. 교사 화면을 열면 방이 자동으로 만들어지고 **방 코드와 QR**이 표시됩니다. 상단의 방 코드나 **크게 보기**를 누르면 TV용 안내 화면이 뜹니다.
2. 모둠 대표 기기로 들어와서 자기 모둠을 고릅니다.
3. 교사 화면에서 **게임 시작**을 누릅니다.
4. 교사 화면을 새로고침하거나 껐다 켜도 같은 브라우저라면 같은 방, 같은 진행 상황으로 돌아옵니다.
5. 다른 반 수업 때는 **새 방 만들기**를 누르세요. 설정과 문제은행은 그대로 가져가고 게임만 새로 시작됩니다.

## 구조 메모 (유지보수용)

- **게임 판정은 교사 화면에서만** 합니다. 학생 기기는 "주사위 굴리기", "답 제출" 신호만 보냅니다.
- 게임 상태는 `rooms` 테이블의 `state`(JSON) 한 칸에 저장됩니다. 교사 화면이 `save_room` 함수로 저장하면 Supabase Realtime이 학생 화면으로 바로 전달합니다.
- 학생의 행동 신호와 교사 화면의 연결 신호는 Realtime broadcast 채널(`room-방코드`)로 오갑니다.
- 저장(쓰기)은 교사 키가 있어야만 됩니다. 교사 키는 교사 브라우저(localStorage)에만 있고, DB에는 해시로 저장됩니다. 그래서 학생이 방 코드를 알아도 게임 상태를 바꿀 수 없습니다.
- `config.js`를 비워 두면 **로컬 테스트 모드**로 동작합니다. 같은 브라우저 탭끼리만 연결되니 배포 전 점검용으로 쓰세요.

## 참고

- 3D 화면(Three.js)과 라이브러리를 CDN에서 불러오므로 인터넷 연결이 필요합니다.
- 오래된 방을 정리하려면 `schema.sql` 맨 아래의 정리 SQL을 SQL Editor에서 실행하세요.
- Supabase 무료 플랜 프로젝트는 오래 쓰지 않으면 일시 정지됩니다. 수업 전에 대시보드에서 상태를 확인하세요.
