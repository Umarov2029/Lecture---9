# ***JavaScripte***

## ***lecture 9***

## *TABLE OF CONTENS*

## 📅 New Date

#### Абяткхои дата ч хел сохта мешавад:

#### - New Date()



#### - New Date(milliseconds)

#### - New Date(date string)

#### - New Date(year, month, day, hours,minutes,seconds,milliseconds)

# 📘 Date Methtod Get

| Метод|Тавсиф|
|---|---|
|`getFullYear()`|Соли пурра|
| `getMonth()`| Моҳи сол (аз 0 то 11)|
| `getDate()`| Рӯзи моҳ|
| `getDay()`| Рӯзи ҳафта (аз 0 то 6, якшанбе = 0)|
| `getHours()`| Соат (аз 0 то 23)|
| `getMinutes()`| Дақиқа|
| `getSeconds()`| Сония|
| `getMilliseconds()`| Миллисония|
| `getTime()`|Вақт дар миллисония аз 1 январи 1970|
| `getTimezoneOffset()`| Фарқ бо UTC дар дақиқаҳо|

## 📌 Мисол:

```js
let date = new Date()
date.setFullYear(2025) // —> 2025
date.setMonth(8) // —> 09
date.setDate(28) // —> 28
date.setHours(18) // —> 18
date.setMinutes(0) // —> 00
date.setSeconds(0) // —> 00
date.setMilliseconds(0) // —> 00
console.log(date); // —> 2025-09-28T13:00:00.000Z
```

## 🔧 New Set



| Метод | Тавсиф | Намуна |
|---|---|---|
| `setFullYear(year)`   | Тағйири сол | `date.setFullYear(2025)` |
| `setMonth(month)`     | Тағйири моҳ (аз 0 то 11) | `date.setMonth(8)` |
| `setDate(day)`        | Тағйири рӯзи моҳ | `date.setDate(28)` |
| `setHours(hour)`      | Тағйири соат | `date.setHours(20)` |
| `setMinutes(min)`     | Тағйири дақиқа | `date.setMinutes(45)` |
| `setSeconds(sec)`     | Тағйири сония | `date.setSeconds(30)` |
| `setMilliseconds(ms)` | Тағйири миллисония | `date.setMilliseconds(500)` |
| `setTime(msSince1970)`| Тағйири вақт бо миллисония аз 1970 | `date.setTime(1769791000000)` |

## 📌 Мисол: 

```js
let set = new Date();
set.setFullYear(2025);       // Соли 2025
set.setMonth(8);             // Моҳи сентябр (моҳҳо аз 0 сар мешаванд)
set.setDate(28);             // Рӯзи 28
set.setHours(20);            // Соати 20:00
set.setMinutes(45);          // 45 дақиқа
set.setSeconds(30);          // 30 сония
set.setMilliseconds(500);    // 500 миллисония
console.log(set);
```

## 🗺️ New Map

| Метод | Тавсиф |
|---|---|
| `new Map()`   | як объекти нав месозад |
| `set()`     | Калид ва арзишро ба Map илова мекунад |
| `get()`        | Арзиши марбут ба калидро бармегардонад |
| `has()`      | Санҷиш мекунад, ки оё калид вуҷуд дорад |
| `delete()`     | Калид ва арзиши марбутро нест мекунад |
| `forEach()`     | Барои ҳар як ҷуфт функсияро иҷро мекунад|
| `entries()` |Итератор барои ҳамаи ҷуфтҳои [key, value]|
| `setTime(msSince1970)`| Тағйири вақт бо миллисония аз 1970|

## 📌 Мисол

```js
let Map = new Map();

Map.set('language', 'JavaScript');
Map.set('year', 2025);

console.log(Map.get('language')); // 'JavaScript'
console.log(Map.has('year'));     // true
console.log(Map.size);            // 2

Map.forEach((value, key) => {
  console.log(`${key} => ${value}`);
});
// language => JavaScript
// year => 2025
```
