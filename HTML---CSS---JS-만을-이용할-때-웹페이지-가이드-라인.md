# 순서대로 

# 1. 오픈 그래프 작성
```html
 <meta property="og:type" content="website" />
 <meta property="og:site_name" content="사이트 이름" />
 <meta property="og:title" content="타이틀" />
 <meta property="og:description" content="설명."/>
 <meta property="og:image" content="이미지 경로" />
 <meta property="og:url" content="보여질 사이트 경로" />
```

# 2. Reset-css CDN 적용 (기본 웹페이지 속성 제거를 위함)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reset-css@5.0.1/reset.min.css">
```

# 3. 메인으로 사용할 Font 선택
[Google Fonts](https://fonts.google.com/)
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700&family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
```

# 4. CSS 폴더를 만든 후 CSS 파일 생성 후 연결
```html
<link rel="stylesheet" href="./css/index.css" />
```
이후 , css 파일의 body 태그에 기본 적용시킨다
```html
font-size: 16px;
line-height: 1;
font-family: 'Roboto', sans-serif;
word-break: keep-all;
```

# 5. 이후 BODY 태그 안 작업 시작
### A. header 영역
```html
<header>
  <!-- 화면 중앙에 컨텐츠를 보이게 하기 위함 -->
  <div class="inner"> 
    <!-- 기본구조 -->
  </div>
</header>

```