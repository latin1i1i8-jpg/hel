# 🎮 RPG 서버 v1.2.11

---

## ✨ v1.2.11 기능

✅ 아이템 한 번만 지급
✅ 처음엔 마법 없음 (무직 주민에게 배우기)
✅ 마을 스폰
✅ 마나 자동 회복 (3초마다 1씩)
✅ 막대기 유지 (죽어도)
✅ 4가지 마법 시스템
✅ 3개 행성
✅ 시련의 탑

---

## 📋 포함 파일

```
✅ eula.txt
✅ server.properties
✅ bukkit.yml
✅ spigot.yml
✅ permissions.yml
✅ ops.json / whitelist.json
✅ banned-*.json
✅ usercache.json
✅ plugins/ (비어있음)
```

---

## 🚀 필수 파일 4개 (별도 다운로드)

### 1️⃣ Paper 1.20.4 JAR
```
→ https://papermc.io/downloads/paper
→ server.jar 로 이름 변경
→ /home/container/ 에 업로드
```

### 2️⃣ Geyser-Spigot.jar
```
→ https://ci.opencollab.dev/job/GeyserMC/job/Geyser/job/master/lastSuccessfulBuild/
→ /home/container/plugins/
```

### 3️⃣ floodgate-spigot.jar
```
→ https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/master/lastSuccessfulBuild/
→ /home/container/plugins/
```

### 4️⃣ rpg-core-plugin.jar (v1.2.11)
```
→ GitHub Actions로 빌드
→ /home/container/plugins/
```

---

## 📂 최종 구조

```
/home/container/
├── server.jar
├── eula.txt
├── server.properties
├── bukkit.yml
├── spigot.yml
└── plugins/
    ├── rpg-core-plugin.jar
    ├── Geyser-Spigot.jar
    └── floodgate-spigot.jar
```

---

## ⚙️ 스폰 설정

plugins/RpgCore/config.yml:

```yaml
spawn:
  world: world
  x: 100.5
  y: 65
  z: 200.5
```

변경 후 서버 재시작!

---

## 🎮 플레이

```
처음 접속 → 마을 스폰
무직 주민 우클릭 → 마법 배우기
막대기 우클릭 → 마법 시전
```

---

**버전: 1.2.11** 🎉
