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
package testing;

import java.util.Objects;

public class EqualsDemoClass {

	int int_field;

	String string_field;

	public EqualsDemoClass(int int_field, String string_field) {
		this.int_field = int_field;
		this.string_field = string_field;
	}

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
		if (obj instanceof EqualsDemoClass) {
			// преобразование типа
			return this.equals((EqualsDemoClass) obj);
		}
		return false;
	}

	private boolean equals(EqualsDemoClass obj) {
		// сравнение полей
		// простые поля сравниваются операцией ==
		// ссылки при помощи Objects.equals
		return int_field == obj.int_field && Objects.equals(string_field, obj.string_field);
	}
}
````

## Тестирование
```
package testing;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

public class EqualsDemoClassTest {

	EqualsDemoClass testable;

	@BeforeEach
	public void setup() {
		testable = new EqualsDemoClass(10, "abc");
	}

	@AfterEach
	public void teardown() {
	}

	@Test
	public void equals() {
		final EqualsDemoClass obj = new EqualsDemoClass(testable.int_field, testable.string_field);
		assertTrue(testable.equals(obj));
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
		final EqualsDemoClass obj = new EqualsDemoClass(-1, testable.string_field);
		assertFalse(testable.equals(obj));
	}

	@Test
	public void equals_different_string_field() {
		final EqualsDemoClass obj = new EqualsDemoClass(testable.int_field, "");
		assertFalse(testable.equals(obj));
	}
}
```

## Дополнительно
Подробнее с реализацией можно ознакомиться в статье [How to Implement Java's equals Method Correctly](https://www.sitepoint.com/implement-javas-equals-method-correctly/)