## **📌 1. 브랜치 전략 (Git Flow)**

브랜치 | 설명
-- | --
main | 🚀 운영(Production) 배포 브랜치
develop | 🛠 개발 브랜치 (테스트 서버 배포)
feat/* | ✨ 기능 개발 브랜치 (예: feat/login)
fix/* | 🐛 버그 수정 브랜치 (예: fix/login-error)
hotfix/* | 🚨 긴급 수정 브랜치 (예: hotfix/payment-bug)


## **📌 2. 커밋 메시지 규칙 (Conventional Commits)**


태그 | 설명
-- | --
feat | ✨ 새로운 기능 추가
fix | 🐛 버그 수정
docs | 📝 문서 수정
refactor | 🔨 코드 리팩토링 (기능 변경 없음)
test| ✅ 테스트 코드 추가/수정
chore| 🔧 기타 변경 (빌드, 설정 변경 등)

**📌 커밋 메시지 예시**
<pre><code>git commit -m &quot;feat:[#이슈번호] 로그인 기능 추가&quot;
git commit -m &quot;fix:[#이슈번호] 로그인 버튼 클릭 오류 수정&quot;
git commit -m &quot;docs:[#이슈번호] README 업데이트&quot;
git commit -m &quot;refactor:[#이슈번호] API 호출 구조 개선&quot;
git commit -m &quot;test:[#이슈번호] 회원가입 유닛 테스트 추가&quot;</code></pre>



## **📌 3. Pull Request (PR) 규칙**
* ✅ PR 작성 시 반드시 지정된 템플릿을 사용하여 일관성을 유지
* ✅ PR 내용은 코드 리뷰 및 협업을 원활하게 하기 위한 최소한의 정보를 포함해야 함


## **📌 4. Git Flow 기반 브랜치 병합 규칙**


<pre><code>feat/*, fix/*  ---&gt;  develop  ---&gt;  main
hotfix/*  ---&gt;  main
                |
                └──&gt; develop (hotfix 적용)</code></pre>


<p class="p1"><span class="s1">📌 </span><b>PR 머지 규칙</b><b></b></p>
<p class="p2"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>모든 <span class="s2">feat/*</span>, <span class="s2">fix/*</span> 브랜치는 <span class="s2">develop</span>으로 병합</p>
<p class="p2"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>운영 배포 시 <span class="s2">develop</span> → <span class="s2">main</span>으로 병합</p>
<p class="p2"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>긴급 수정(<span class="s2">hotfix/*</span>)은 <span class="s2">main</span>에 즉시 반영 후, <span class="s2">develop</span>에도 병합</p>


## **📌 5. 자주 발생하는 Git 브랜치 문제 해결**


🔹 **작업 중인 브랜치를 잘못 생성했을 때**

```
git branch -m 잘못된브랜치이름 새로운브랜치이름
```

🔹 **브랜치 삭제 방법**

```
git branch -d feature/login  # 로컬 브랜치 삭제
git push origin --delete feature/login  # 원격 브랜치 삭제
```

🔹 **PR을 병합하려고 하는데 충돌 발생**


