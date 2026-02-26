0. 제일 처음 시작할 때 한 번!
npm create vite@latest .

1. 현재 상태 확인 (선택이지만 추천)

git status

→ 빨간색(Untracked files)으로 뜨는 게 **아직 레포에 안 올라간 파일들**

---

2. 레파지토리에 추가 안 된 파일 전부 추가

git add .

- 현재 폴더 기준 **모든 새 파일 + 변경 파일** 스테이징
- 가장 많이 쓰는 명령어

---

3.커밋

git commit -m "메세지"

메시지는 상황에 맞게 바꿔도 됨

---

4.원격 레파지토리에 업로드

git push


---

## 🔍 만약 이런 경우라면?

### ❗ 특정 파일/폴더만 빼고 싶을 때

1. `.gitignore` 파일 생성
2. 제외할 파일 작성 후


git add .
git commit -m "Add files with gitignore"
git push


---

### ❗ `.gitignore`에 이미 있는데 올라가야 할 파일이 안 보일 때

git add -f 파일명


---

## 🔁 한 번에 요약


git add .
git commit -m "Add files"
git push

