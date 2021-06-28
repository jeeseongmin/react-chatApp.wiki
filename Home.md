# 🔥 React ChatApp with Firebase 🔥

👏 7월 Intensive Client Bootcamp + 멘토링 by Ringle 👏

## Week 1️⃣

`React`를 알아가는 단계로, 기본적인 `react basic`과 `state`, `firebase`를 이용해 `Login`, `Signup` 한 뒤 `deploy`까지 해보기.

🏆 Challenge

1. Password validation (7자 이상)
   - Password는 input value의 length로 판단한다.
2. Email validation ( ~~@~~ )
   - Email validation은 자바스크립트의 정규 표현식을 사용하여 만든다.
     ++ regex : 텍스트의 형식이 우리가 지정한 텍스트의 형식인지를 평가하는 것.

**나의 코드**

```
const reg_email =
    /^([0-9a-zA-Z_\.-]+)@([0-9a-zA-Z_-]+)(\.[0-9a-zA-Z_-]+){1,2}$/;
if (!reg_email.test(person.email)) {
    alert("이메일은 ~@~ 형식을 맞춰주세요!");
    return ;
} else if (person.pw.length < 6) {
    alert("패스워드는 7자 이상 입력해주세요.");
    return ;
} else {
    alert("제출 완료");
}
```

🙆‍♂️ **sungpah님 코드**

```
const validateEmail = (email) => {
    const re = /^(([^<>()[\]\\.,;:\s@"]+(\.[^<>()[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
    return re.test(email.toLowerCase());
}

const submit = () => {
	if(pw.length < 6) {
		alert('password가 너무 짧습니다.')
		return ;
	}

	if(!validateEmail(email)){
		alert('올바른 이메일을 입력해주세요');
		return ;
	}

	//제출 api 실행
}
```

3. 필드 증가에 따른 State와 onChange 간소화

   - 모든 필드를 포함하는 하나의 `object`를 `State`로 만든다.
     그리고 해당 객체를 관리하는 `onInfoChange`라는 하나의 함수를 만들어서 관리한다.
     그렇게 되면, 필드가 늘어날 때마다 추가할 것이 줄어든다.

   🙆‍♂️ **sungpah님 코드**

   ```
   const onInfoChange = (e, key) => {
   	const cp = { ...person };
   	cp[key] = e.target.value;
   	setPerson(cp);
   };
   ___중략___

    <input onChange={e => onChange(e, "email")} value={onInfoChange.email}/>
    <input onChange={e => onChange(e, "pw")} value={onInfoChange.pw}/>

   ```

   _input에서 onInfoChange(e, "email") 이라고만 전달해주면, onInfoChange 함수 내부에서 `email`이라는 키를 찾아서 해당 값을 바꿔준 뒤에, 해당 객체에 다시 저장해주는 방식이다._

4. 효율적인 html 구조 구상
   - input의 유형 별로 component를 구분한다.
     예를 들어서 `text, radio, checkbox, password, select` 처럼 여러 형태의 input이 있을 것이므로, 이 다섯개의 유형만 정해주고, Component라는 폴더에 `textInput, radioInput, checkboxInput, passwordInput, selectInput` 의 컴포넌트를 생성한다.
     아직 redux를 배우지 않은 상태이기 때문에 redux를 배우고 나서 state들을 컴포넌트에서 관리할 수 있을 것 같다.

## Week 2️⃣

## Week 3️⃣

## Week 4️⃣
