Сделай Android-приложение из двух Activity: 
1. MainActivity 
Кнопка "Открыть TwoActivity". 
При нажатии запускается TwoActivity через явный интент. 
2. TwoActivity  
При создании (onCreate) показывает на экране текст:
«Я запустился!» 
Кнопка "Открыть браузер" — запускает неявный интент для открытия сайта (например, https://developer.android.com). 
Кнопка "Вернуться назад" — закрывает активити (finish()). 
3. Дополнительно по жизненному циклу 
В каждой Activity переопредели методы: 
- onCreate() 
- onStart() 
- onResume() 
- onPause() 
- onStop() 
- onDestroy()
  
В каждом методе добавь Log.d("Lifecycle", "onCreate MainActivity") (и аналогично для других методов и TwoActivity).


![first_acivity](img/1.png)

---

![second_acivity](img/2.png)


---

![browser](img/3.png)


---

![logs](img/4.png)
