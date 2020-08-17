# Метод Equals

Страница содержит рекомендации по реализации метода `equals`.

## Требования
Метод `equals` реализует отношение равенства между двумя объектами. Для него характерны следующие свойства:
* _Рефлексивность_: для любого не нулевого объекта `x`, `x.equals(x)` возвращает `true`.
* _Симметричность_: для любых не нулевых объектов `x` и `y`, `x.equals(y)` возвращает `true `если только `y.equals(x)` возвращает `true`.
* _Транзитивность_: для любых не нулевых объектов `x`, `y` и `z`, если `x.equals(y)` возвращает `true `и `y.equals(z)` возвращает `true`, то `x.equals(z)` тоже должно возвращать `true`.
* _Постоянство_: для любых не нулевых объектов `x` и `y`, многократные вызовы `x.equals(y)` должны возвращать одно и тоже значение, информация используемая для сравнения не должна изменяться.
* _Сравнение с null_: для любого не нулевого объекта `x`, `x.equals(null)` должно возвращать `false`.

Подробнее можно ознакомиться в [документации](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#equals-java.lang.Object-) по методу `equals`.

## Реализация
````
@Override
public boolean equals(Object obj) {
	// сравнение с самим собой
	if (this == obj) {
		return true;
	}
	// сравнение с null
	if (obj == null) {
		return false;
	}
	// сравнение типа
	if (obj instanceof ThisClass) {
		// преобразование типа
		ThisClass tc = (ThisClass) obj;
		// сравнение полей
		// простые поля сравниваются операцией ==
		// ссылки при помощи Objects.equals
		return (int_field == tc.int_field) && 
			Objects.equals(string_field, tc.string_field);
	}
	return false;
}
````
Подробнее с реализацией можно ознакомиться в статье [How to Implement Java's equals Method Correctly](https://www.sitepoint.com/implement-javas-equals-method-correctly/)

## Тестирование
```
@Test
public void equals() {
	final ThisClass tc = new ThisClass(testable.int_field, testable.string_field);
	assertTrue(testable.equals(tc));
}

@Test
public void equals_null() {
	assertFalse(testable.equals(null));
}

@Test
public void equals_self() {
	assertTrue(testable.equals(testable));
}

@Test
public void equals_type() {
	assertFalse(testable.equals(new Object()));
}

@Test
public void equals_different_int_field() {
	final ThisClass tc = new ThisClass(-1, testable.string_field);
	assertFalse(testable.equals(edge));
}

@Test
public void equals_different_string_field() {
	final ThisClass tc = new ThisClass(testable.int_field, "");
	assertFalse(testable.equals(edge));
}
```