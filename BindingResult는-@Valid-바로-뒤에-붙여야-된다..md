@Valid어노테이션에 대한 처리는 ModelAttributeMethodProcessor, RequestResponseBodyMethodProcessor에서 모두 다음과 같다.
```
	validateIfApplicable(binder, parameter);
	if (binder.getBindingResult().hasErrors() && isBindExceptionRequired(binder, parameter)) {
	     throw new BindException(binder.getBindingResult());
	 }
```
**validateIfApplicable(binder, parameter)**

위 메서드에서 파라미터에 valid 어노테이션이 있으면 유효성 검사를 하고 에러가 있으면 BindingResult에 담아준다.

**isBindExceptionRequired(binder, parameter)**

```
	protected boolean isBindExceptionRequired(WebDataBinder binder, MethodParameter parameter) {
		int i = parameter.getParameterIndex();
		Class<?>[] paramTypes = parameter.getExecutable().getParameterTypes();
		boolean hasBindingResult = (paramTypes.length > (i + 1) && Errors.class.isAssignableFrom(paramTypes[i + 1]));
		return !hasBindingResult;
	}
```
i 에 현재 파라미터(@Valid 어노테이션에서 통과하지 못한, 유효성 검사를 통과하지 못한)의 인덱스가 담겨있다.
i+1 번째 인덱스의 파라미터가의 타입이 Errors의 하위 타입인지 검사한다.
따라서 @Valid에서 유효성 검사를 통과하지 못한 파라미터의, 다음 파라미터가 BindingResult인 경우에는 BindException을 던지지 않는다. 
하지만 아닌 경우에는 BindException를 던진다.
> 결론

@ModelAttribute, @RequestBody에 상관없이 BindingResult는 @Valid 바로 뒤에 붙여야 된다.