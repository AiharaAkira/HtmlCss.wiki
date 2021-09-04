```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
  <title>해변의 몽숭이</title>
  <meta charset="utf-8">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <img src="images/beach.png" width="500">
  <img src="images/mongsoong.png" width="100" class="mongsoong">
  <a href="Artist/index.html"><img src="btn/pngegg.png" width="50px" class="btn"></a>
  <a href="letter/index.html"><img src="btn/pngegg.png" width="50px" class="btn2"></a>
</body>
</html>
```

```
img {
    display: block;
    margin: 0 auto;
  }
  
  .mongsoong {
  
    position: relative;
  
    bottom: 100px;
  
    left: 200px;
  }
  
  .btn{
    position: relative;
  
    bottom: 150px;
  
    right: 200px;
  }

  .btn2{
    position: relative;
  
    bottom: 200px;
  
    left: 100px;
  }
```

```
<!DOCTYPE html>
<html>
<head>
  <title>우표 붙이기</title>
  <meta charset="utf-8">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
<div class="env-div">
  <img src="images/envelope.png" width="500">
  <img src="images/stamp.png" width="50" class="stamp">
  <div class="address">
    Sineui Kim<br>
    1234 Codeit #101
  </div>
  <a href="../index.html"><img src="../btn/pngegg.png" width="50px" class="btn"></a>
</div>
</body>
</html>
```

```
.env-div {
    width: 500px;
    height: 232px;
    position: relative;
  }
  
  .address {
    font-family: cursive;
    position: absolute;
    bottom: 30px;
    left: 30px;
  }

  .stamp{
    position: absolute;
    top: 30px;
    right: 30px;
  }

  .btn{
      position: relative;
      bottom: 80px;
      left: 200px;
  }

```

# 포지셔닝

positioning, CSS를 이용해서 HTML 엘리먼트들의 위치를 제어하는 방법

​

## 상대위치(relative positioning)

> position:relative
> 자신의 위치를 기준으로 한 상대위치 값을 지정한다.
> 자식 엘리먼트의 크기에 따라서 부모 엘리먼트의 크기가 자동으로 변경되지만, 엘리먼트의 위치에 따라서는 변경되지 않는다.

​

## 절대위치(absolute positioning)

> position:absolute
> 문서를 기준으로 위치가 정해지기 때문에 부모 엘리먼트의 위치와는 무관하다.
> 엘리먼트의 크기가 부모 엘리먼트의 크기에 반영되지 않는다. 

​

## 고정위치(fixed positioning)

> position:fixed
> 문서를 기준으로 위치가 정해지기 때문에 부모 엘리먼트의 위치와는 무관하다.
> 엘리먼트의 크기가 부모 엘리먼트의 크기에 반영되지 않는다.
> 스크롤의 영향을 받지 않는다.

​

## 정적위치(static positioning)

> position:static
> 자식 엘리먼트의 크기에 따라서 부모 엘리먼트의 크기가 자동으로 변경된다.
> position 속성의 값을 지정하지 않으면 기본적으로 static의 값이 주어진다.
> left, top, right, bottom과 같은 offset이 무시된다.

source:
https://www.codeit.kr/learn/courses/web-publishing/567

https://opentutorials.org/course/1074/60
