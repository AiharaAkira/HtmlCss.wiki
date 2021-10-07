# HTML

## HTML
(HyperText Markup Language)은 웹을 이루는 가장 기초적인 구성 요소로,<br> 웹 콘텐츠의 의미와 구조를 정의할 때 사용합니다. HTML 이외의 다른 기술은 일반적으로 웹 페이지의 모양/표현 (CSS), 또는 기능/동작 (JavaScript)을 설명하는 데 사용됩니다.

​

## Hypertext

 "Hypertext(하이퍼텍스트)"란 웹 페이지를 다른 페이지로 연결하는 링크를 말합니다.<br> 링크는 웹의 근본적인 속성으로, 인터넷에 자료를 올리고 다른 사람이 만든 페이지로 링크함으로써 여러분도 월드 와이드 웹 세계의 능동적인 일원이 될 수 있습니다.

​

 html - 홈페이지 뼈대

    css - 디자인 처리

    javaScript - 이벤트 처리

​

​

## font

<font>태그는 글자를 꾸미는데 가장 기본이 되는 태그입니다.

<font>태그는 size, color, face 3가지의 속성을 가집니다.

```

<font size="7" face="굴림" color="purple">
    your text
</font>
```

## h1~6


HTML h1–h6 요소는 6단계의 구획 제목을 나타냅니다. 구획 단계는 h1이 가장 높고 h6은 가장 낮습니다.


```
a{
 <h1>제목용 제일 큰</h1>

<h6>제목용 제일 작은</h6>
}
```

## ol

HTML ol 요소는 정렬된 목록을 나타냅니다. 보통 숫자 목록으로 표현합니다.


```
<ol type="i">

<li>HTML</li>

<li>CSS</li>

<li>JS</li>


</ol>
```





## ul


HTML ul 요소는 정렬되지 않은 목록을 나타냅니다. 보통 불릿으로 표현합니다.

```

<ul style="list-style: disc;">
    <li>쌀국수</li>
    <li>볶음밥</li>
    <li>짜장면</li>
</ul>
```

## marquee

<marquee></marquee> 태그는 많이 보았다싶이 텍스트를 좌우상하로 움직이는 태그이다.\
```

<marquee behavior="alternate" bgcolor="yellow" direction="">(> 3 <)</marquee>
```
​
## 상대경로(.html 기준)

​

## 절대경로

        .. : 한단계 위의 폴더 

        . : 현재 폴더

        / : 거기에

​

## img

HTML <img> 요소는 문서에 이미지를 넣습니다.

```
   <img title="pink" alt="illust" src="3.png" width="300px">
    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR_S_4T-ibOAuzVtFbxs_NXfNNkJ0iv5ohyWg&usqp=CAU" width="300px" >
    <img src="../2.jpg" width="300px">
```
​

## video

HTML <video> 요소는 비디오 플레이백을 지원하는 미디어 플레이어를 문서에 삽입합니다. 오디오 콘텐츠에도 사용할 수 있으나, <audio> 요소가 사용자 경험에 좀 더 적합합니다.


```
<video controls width="250">

    <source src="/media/cc0-videos/flower.webm"
            type="video/webm">

    <source src="/media/cc0-videos/flower.mp4"
            type="video/mp4">

    Sorry, your browser doesn't support embedded videos.
</video>
```
​

## embed

HTML <embed> 요소는 외부 어플리케이션이나 대화형 컨텐츠와의 통합점을 나타냅니다.

```

  <embed  controls loop src="1.jpg" width="400px">
```

​
##   HTTP(Hyper Text Transfer Protocol)

        텍스트 기반의 통신 규약으로 인터넷에서 데이터를 주고받을 수 있는 프로토콜

        파일 열기o

​

        브라우저가 열 수 있으면 열어줌(못여는 건 다운로드)

## a



    
   a 태크 : GET방식 요청

        값을 입력은 할 수 있는데

        활용은 못함.

        쓰려면 java, js

​
```
<a href="https://www.daum.net/">다음</a><br>
```

## input

HTML <input> 요소는 웹 기반 양식에서 사용자의 데이터를 받을 수 있는 대화형 컨트롤을 생성합니다. 사용자 에이전트에 따라서 다양한 종류의 입력 데이터 유형과 컨트롤 위젯이 존재합니다. 입력 유형과 특성의 다양한 조합 가능성으로 인해, <input> 요소는 HTML에서 제일 강력하고 복잡한 요소 중 하나입니다.

​
```
 <input type="text"> 1번 <br>
    <input type="button" value="버튼!!"> 2번 <br>
    <input type="checkbox" >4번<br>
    <input type="password">5번<br>
    <input type="file">6번<br>
    <input type="datetime-local">7번<br>
    <input type="radio">8번<br>
```

## button

HTML <button> 요소는 클릭 가능한 버튼을 나타냅니다. 버튼은 양식 내부는 물론 간단한 표준 버튼 기능이 필요한 곳이라면 문서 어디에나 배치할 수 있습니다. 기본값의 HTML 버튼은 사용자 에이전트의 호스트 플랫폼과 비슷한 디자인을 따라가지만, 외형은 CSS로 변경할 수 있습니다.

```
<button>버튼!</button>3번
```

## table, tr, td

HTML table 요소는 행tr과 열td로 이루어진 표를 나타냅니다.


```
 <table border="1" width="200px" height="200px">
        <tr>
            <td colspan="2">1</td>
            <td rowspan="2">3</td>
        </tr>
        <tr>
            <td rowspan="2">4</td>
            <td>5</td>
           
        </tr>
        <tr>
            
            <td colspan="2">8</td>
            
        </tr>
    </table>
```

# css

​
## css
HTML와 같이 CSS는 실제로 프로그래밍 언어는 아닙니다. 마크업(markup) 언어 도 아닙니다. Style sheet 언어 입니다. HTML 문서에 있는 요소들에 선택적으로 스타일을 적용할 수 있다는 말입니다. 예를 들면, HTML 페이지에서 모든 문단 요소들을 선택하고 그 문단 요소들 안에 있는 텍스트를 빨갛게 바꾸려고 한다면 다음과 같이 CSS를 작성할 것입니다.

****가까이 있는게 우선순위 높음****

​

## font-size

​

font-size CSS 속성은 폰트의 크기(대문자 "M"의 크기)를 지정합니다. 폰트 크기를 바꾸면 em 과 ex <length> 단위로 계산된 다른 항목들의 크기를 바꿉니다.

```

a{
    font-size: 60px;
}

```

## color

​

CSS <color> 자료형은 sRGB 색 공간의 한 색을 표현하며, 추가로 알파 채널 투명도 값도 가질 수 있어 자신이 가리키는 색상과 배경이 어떻게 합성되어야 하는지 지정할 수 있습니다.

```

a{
    color: red;
}

```

## background-color

​

CSS background-color 속성은 요소의 배경 색을 지정합니다.

​
```

a{
    background-color: green;
}

```

## font-weight

​

font-weight CSS 속성은 폰트(font)의 가중치(weight)나 굵기(boldness)를 명시한다. 몇몇 폰트들은 normal 나 bold 일 때만 가능하다. 


```

p .a2{
    font-weight: bold;
}

```


## border-width

CSS border-width 단축 속성은 요소 네 면 테두리의 너비를 설정합니다.

​
```

border-width: 10px;


```


## border-radius

CSS border-radius 속성은 요소 테두리 경계의 꼭짓점을 둥글게 만듭니다. 하나의 값을 사용해 원형 꼭짓점을, 두 개의 값을 사용해 타원형 꼭짓점을 적용할 수 있습니다.

​
```

border-radius: 10px;

```

## border-color

border-color CSS 단축 속성은 모든 면의 테두리 색상을 설정합니다.


```

border-color: hotpink;

```
​

## width

CSS width 속성은 요소의 너비를 설정합니다. 기본값은 콘텐츠 영역의 너비이지만, box-sizing이 border-box라면 테두리 영역의 너비를 설정합니다.


```

width: 230px;

```


## height

height CSS 속성은 요소의 높이를 지정합니다. 기본값은 콘텐츠 영역의 높이지만, box-sizing이 border-box라면 테두리 영역의 높이를 설정합니다.


```

height: 60px;

```


## outline-color

outline-colorCSS 속성은 요소의 외곽선의 색상을 설정합니다.


```

outline-color: aquamarine;

```


## background-image

CSS background-image 속성은 요소의 배경 이미지를 한 개나 여러 개 지정합니다.


```

background-image: url("../2.jpg");

```


## background-repeat

CSS background-repeat 속성은 배경 이미지의 반복 방법을 지정합니다. 가로축 및 세로축을 따라 반복할 수 있고, 아예 반복하지 않을 수도 있습니다.


```

background-repeat: no-repeat;

```
​


## background-size

CSS background-size 속성은 요소 배경 이미지의 크기를 설정합니다. 그대로 두거나, 늘리고 줄이거나, 공간에 맞출 수 있습니다.


```

background-size: 100%;

```


## position

CSS position 속성은 문서 상에 요소를 배치하는 방법을 지정합니다. top (en-US), right (en-US), bottom (en-US), left (en-US) 속성이 요소를 배치할 최종 위치를 결정합니다.

​

## fixed

요소를 일반적인 문서 흐름에서 제거하고, 페이지 레이아웃에 공간도 배정하지 않습니다. 대신 뷰포트의 초기 컨테이닝 블록을 기준으로 삼아 배치합니다. 단, 요소의 조상 중 하나가 transform, perspective, filter 속성 중 어느 하나라도 none이 아니라면 (CSS Transforms 명세 참조) 뷰포트 대신 그 조상을 컨테이닝 블록으로 삼습니다. (perspective와 filter의 경우 브라우저별로 결과가 다름에 유의) 최종 위치는 top, right, bottom, left 값이 지정합니다.

이 값은 항상 새로운 쌓임 맥락을 생성합니다. 문서를 인쇄할 때는 해당 요소가 모든 페이지의 같은 위치에 출력됩니다.

​
```

position: fixed;

```
​

​

​

# cf)

```

br은 한줄 바꾸기<br>

 hr은 가로선, 한줄 바꾸기 <hr>

 p는 단락 <p>

a&lt;b a&gt;b

a less than b   a greater than b

&nbsp; 띄어쓰기

```

​

http://www.homejjang.com/03/html.php/font.php

https://developer.mozilla.org/ko/