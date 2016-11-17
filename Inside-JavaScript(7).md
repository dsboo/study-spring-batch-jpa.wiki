## jQuery 소스 분석

jQuery는 웹을 개발할 때 필요한 DOM 파싱, 이벤트 처리나  Ajax 같은 기능을 아주 쉽게 작성할 수 있게 도와주는 라이브러리이다.

### JQuery 1.0 소스 코드 구조

#### jQuery 함수 객체

```JAVASCRIPT

function jQuery(a,c) {

	// Shortcut for document ready (because $(document).each() is silly)
	if ( a && a.constructor == Function && jQuery.fn.ready )
		return jQuery(document).ready(a);

	// Make sure that a selection was provided
	a = a || jQuery.context || document;

	// Watch for when a jQuery object is passed as the selector
	if ( a.jquery )
		return $( jQuery.merge( a, [] ) );

	// Watch for when a jQuery object is passed at the context
	if ( c && c.jquery )
		return $( c ).find(a);
	
	// If the context is global, return a new object
	if ( window == this )
                //  jquery() 함수의 가장 중요한 부분으로 jQuery객체를 생성하는 부분이다.
		return new jQuery(a,c); 
	// Handle HTML strings
	var m = /^[^<]*(<.+>)[^>]*$/.exec(a);
	if ( m ) a = jQuery.clean( [ m[1] ] );

	// Watch for when an array is passed in
	this.get( a.constructor == Array || a.length && !a.nodeType && a[0] != undefined && a[0].nodeType ?
		// Assume that it is an array of DOM Elements
		jQuery.merge( a, [] ) :

		// Find the matching elements and save them for later
		jQuery.find( a, c ) );

  // See if an extra function was provided
	var fn = arguments[ arguments.length - 1 ];
	
	// If so, execute it in context
	if ( fn && fn.constructor == Function )
		this.each(fn);
}

```


#### 변수 $를 jQuery() 함수로 매핑

```JAVASCRIPT

//$('#myDiv').
//일반적으로 개발자 들이 jQuery를 사용할 때 jQuery()함수를 호출하는 대신
//$()과 같은 형태로 jQuery의 기능을 호출하는데, 아래와 같이 jQuey함수를
//$ 변수에 매핑시켯기 때문이다.
var $ = jQuery;

```

#### jQuery.prototype 객체 변경

jQuery() 함수 정의 후 jquery.protorypr 디폴트 객체를 리터럴 형식의 다른 객체로 변경하고 이 변경된 jQuery의 프로토타입을 jQuery.fn 프로퍼티가 참조하게된다.

이후에 생성된 jQuery 객체 잉ㄴ스턴스는 변경된 프로토타입 객체에 정의된 다양한 메서드를 프로토타입 체이닝으로 사용할 수 있다.

```JAVASCRIPT

jQuery.fn = jQeury.prototype = {

    jquery : "$Rev$",
    size : function(){
        return this.length;
    },
....
}

```

#### 객체 확정 - extend() 메서드

```JAVASCRIPT

//첫번째 인자로 전달된 obj객체에 두번째 인자의 모든 프로퍼티를 추가한다.
//두번째 인자가 null이면 extend함수를 호출한 객체(this)에 obj의 프로퍼티를 복사한다.
jQuery.extend = jQuery.fn.extend = function(obj,prop) {
	if ( !prop ) { prop = obj; obj = this; }
	for ( var i in prop ) obj[i] = prop[i];
	return obj;
};

```

```JAVASCRIPT

//아래 코드는 jQuery 라이브러리 내부에서 extend() 함수를 호출한 경우이며
//아래와 같이 호출하면 jQuery() 함수에 인자로 전달한 리터럴의 프로퍼티가 추가된다.
jQuery.extend({
    init: function(){
        jQuery.initDone = true;
    }
....
},

each: function( obj, fn, args ) {
    if ( obj.length == undefined )
        for ( var i in obj )
            fn.apply( obj[i], args || [i, obj[i]] );
    else
        for ( var i = 0; i < obj.length; i++ )
            fn.apply( obj[i], args || [i, obj[i]] );
    return obj;
},
....
});

```

```JAVASCRIPT
//아래와 같이 jQuery.fn.extend() 함수를 호출하면 jQuery() 함수의 프로토타입의
//기능을 확장하게된다.
jQuery.fn.extend({

    // We're overriding the old toggle function, so
    // remember it for later
    _toggle: jQuery.fn.toggle,
    toggle: function(a,b) {
        // If two functions are passed in, we're
        // toggling on a click

```

#### jQuery 소스 코드의 기본 구성 요소

jQuery 소스 코드는 크게 세 부분으로 구성된다.

- jQuery 함수 객체
- jQuery.prototype 객체
- jQuery 객체 인스턴스

### jQuery의 id 셀렉터 동작 분석

jQuery의 가장 기본적인 기능은 HTML 문서에서 원하는 DOM 객체를 선택한 후 해당 객체의 속성을 변경하거나 효과, 이벤트 등을 처리하는 것이다.

#### $("#myDiv") 살펴보기

$("#myDiv")는 jQuery("#myDiv")를 의미한다.

```JAVASCRIPT

function jQuery(a,c) {

	//jQuery("#myDiv")코드에서 "#myDiv"는 string형이므로 실행안됨
	if ( a && a.constructor == Function && jQuery.fn.ready )
		return jQuery(document).ready(a);

	// "#myDiv"는 null이거나 undefined가 아니므로 shot circuit에 의해 a = "#myDiv"로 저장
	a = a || jQuery.context || document;

	// "#myDiv"는 jquery 프로퍼티를 갖고 있지 않으므로 실행되지 않음
        // a 객체가 jquery 객체인지 확인하는 루틴
	if ( a.jquery )
		return $( jQuery.merge( a, [] ) );

	// c는 undefined이므로 실행되지 않음
	if ( c && c.jquery )
		return $( c ).find(a);
	
	// $("#myDiv")는 함수호출 형태이므로 this는 전역객체가 되면서 true이다.
        // 따라서 new jQuery(a,c);가 실행되고 이때 생성되는 객체는 jQuery()의
        // 자식 객체가 되면서 jQuery의 메서드를 프로토타입 체이닝으로 접근할 수 있게된다.
        // 따라서 new jQuery(a,c);가 실행될 때는 this가 전역객체가 아니게되면서 false가 된다.
	if ( window == this )
		return new jQuery(a,c);

	// 아래 정규식은 아래와 같은 의미를 갖는다.
        // 빈 문자열이나 '<' 문자를 제외한 문자나 문자열로 시작하고,
        // 중간에 태그(<>) 형태의 문자ㅏ 문자열이 있으며,
        // 빈 문자열이나 '>' 문자를 제외한 문자나 문자열로 끝난다.
        // "#myDiv" 문자열에서 null을 반환하므로 아래 루틴은 건너뛴다.
	var m = /^[^<]*(<.+>)[^>]*$/.exec(a);
	if ( m ) a = jQuery.clean( [ m[1] ] );

	// "#myDiv"는 문자열이므로 length 프로퍼니 존재
        // nodeType이 정의되어 있지 않음
        // a[0]는 '#'임
        // a[0]는 nodeType 프로퍼티가 없으므로 false
        // 따라서 jQuery.find( a, c )가 실행된다.
	this.get( a.constructor == Array || a.length && !a.nodeType && a[0] != undefined && a[0].nodeType ?
		// Assume that it is an array of DOM Elements
		jQuery.merge( a, [] ) :

		// Find the matching elements and save them for later
		jQuery.find( a, c ) );

  // See if an extra function was provided
	var fn = arguments[ arguments.length - 1 ];
	
	// If so, execute it in context
	if ( fn && fn.constructor == Function )
		this.each(fn);
}

```

#### jQuery.find(a, c) 살펴보기

jQuery.find(a, c) 는 c라는 컨텍스트 안에 a라는 DOM 객체가 있는지 찾는 함수이다.
c가 undefinded이면 - c를 넘겨주지 않으면 - 전역 document에서 검색하게 된다.
jQuery.find("#myDiv")와 같이 실행하면 반환값은 'myDiv'를 id로 갖는 DOM 객체를 포함한 배열이다.

#### this.get() 메서드 살펴보기

this에 DOM객체를 원소로 추가하고 this를 반환하게 된다.

#### 다시 jQuery("#myDiv") 함수로

 jQuery("#myDiv")는 결국 myDiv가 가르키는 DOM 객체를 포함한  jQuery 객체를 반환한다.

### jQuery("#myDiv").text() 살펴보기

myDiv DOM 객체의 자식 노드만큼 돌면서 해당 자식 NODE의 nodeValue를 연결하여 반환한다.

## jQuery 이벤트 핸들러 분석

```JAVASCRIPT

<!DOCTYPE html>
<html>
<head>
    <script src="jquery.js"></script>
</head>
<body>
<div id="clickDiv">Click Here</div>
<script>
    $("clickDiv").click(function() {
        alert('Mouse Click');
    });
</script>
</body>
</html>

```

#### .click메서드 정의

