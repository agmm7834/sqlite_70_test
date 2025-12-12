## 1. SQLite nima va qachon ishlatiladi

**1. SQLite ning asosiy xususiyati nima?**
- A) Server-based ma'lumotlar bazasi
- B) Fayl-asosli embedded ma'lumotlar bazasi
- C) Cloud-based ma'lumotlar bazasi
- D) Faqat web uchun mo'ljallangan

**2. SQLite qaysi dasturlash tillari bilan ishlatilishi mumkin?**
- A) Faqat Python
- B) Faqat Java va C++
- C) Deyarli barcha dasturlash tillari bilan
- D) Faqat web dasturlash tillari

**3. SQLite qachon ishlatilishi tavsiya etiladi?**
- A) Millionlab bir vaqtda foydalanuvchi bo'lganda
- B) Kichik va o'rta hajmdagi ilovalarda
- C) Faqat mobil ilovalarda
- D) Faqat veb-saytlarda

**4. SQLite ma'lumotlari qayerda saqlanadi?**
- A) Bulutda (cloud)
- B) Bitta fayl ichida
- C) Ko'plab fayllarda
- D) Xotirada (RAM)

**5. SQLite ning asosiy afzalliklari:**
- A) Zero-configuration, serverless
- B) Murakkab sozlash kerak
- C) Alohida server talab qiladi
- D) Faqat tarmoq orqali ishlaydi

---

## 2. Data Types

**6. SQLite da nechta asosiy data type mavjud?**
- A) 3 ta
- B) 5 ta
- C) 7 ta
- D) 10 ta

**7. Quyidagi qiymat qaysi data type ga tegishli: 3.14159**
- A) INTEGER
- B) TEXT
- C) REAL
- D) BLOB

**8. NULL qiymat nimani bildiradi?**
- A) Nol (0)
- B) Bo'sh string ("")
- C) Qiymat yo'q
- D) False

**9. TEXT data type maksimal uzunligi:**
- A) 255 belgi
- B) 1000 belgi
- C) 65535 belgi
- D) Cheklanmagan

**10. Quyidagi CREATE TABLE statement to'g'rimi?**
```sql
CREATE TABLE users (
    id INTEGER,
    name TEXT,
    age REAL,
    is_active BOOLEAN
);
```
- A) To'g'ri
- B) BOOLEAN data type xato
- C) REAL age uchun noto'g'ri
- D) INTEGER id uchun noto'g'ri

---

## 3. CREATE TABLE, PRIMARY KEY, UNIQUE, NOT NULL

**11. PRIMARY KEY nima uchun ishlatiladi?**
- A) Qiymatni o'zgartirish uchun
- B) Yozuvni noyob identifikatsiya qilish uchun
- C) Qiymatni saralash uchun
- D) Qiymatni o'chirish uchun

**12. Quyidagi kod natijasi:**
```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);
INSERT INTO students VALUES (1, 'Ali', 'ali@mail.com');
INSERT INTO students VALUES (2, 'Vali', 'ali@mail.com');
```
- A) Ikkalasi ham qo'shiladi
- B) Xatolik: UNIQUE constraint
- C) Xatolik: PRIMARY KEY constraint
- D) Xatolik: NOT NULL constraint

**13. AUTOINCREMENT nima qiladi?**
```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT
);
```
- A) ID ni avtomatik kamaytiradi
- B) ID ni avtomatik oshiradi
- C) ID ni tasodifiy qiymat beradi
- D) ID ni nolga teng qiladi

**14. NOT NULL constraint:**
```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    total REAL
);
INSERT INTO orders (id, total) VALUES (1, 100.0);
```
- A) Muvaffaqiyatli qo'shiladi
- B) Xatolik: user_id NULL bo'lishi mumkin emas
- C) Xatolik: total NULL
- D) Xatolik: id duplicate

**15. Bir nechta ustunni UNIQUE qilish:**
```sql
CREATE TABLE enrollments (
    student_id INTEGER,
    course_id INTEGER,
    UNIQUE(student_id, course_id)
);
```
- A) Faqat student_id UNIQUE
- B) Faqat course_id UNIQUE
- C) Ikkalasining kombinatsiyasi UNIQUE
- D) Xatolik

---

## 4. INSERT, SELECT

**16. INSERT statement sintaksisi to'g'ri yozilgan?**
- A) INSERT students VALUES (1, 'Ali');
- B) INSERT INTO students VALUES (1, 'Ali');
- C) INSERT students (1, 'Ali');
- D) ADD INTO students VALUES (1, 'Ali');

**17. Quyidagi SELECT statement natijasi:**
```sql
CREATE TABLE nums (id INTEGER, value INTEGER);
INSERT INTO nums VALUES (1, 10), (2, 20), (3, 30);
SELECT value FROM nums WHERE id = 2;
```
- A) 10
- B) 20
- C) 30
- D) 1, 2, 3

**18. SELECT * nima qiladi?**
- A) Faqat birinchi ustunni tanlaydi
- B) Faqat oxirgi ustunni tanlaydi
- C) Barcha ustunlarni tanlaydi
- D) Hech narsa tanlamaydi

**19. Qisman ustunlarga INSERT qilish:**
```sql
CREATE TABLE books (id INTEGER, title TEXT, author TEXT);
INSERT INTO books (id, title) VALUES (1, 'Python Guide');
SELECT author FROM books WHERE id = 1;
```
- A) 'Python Guide'
- B) NULL
- C) Empty string
- D) Xatolik

**20. Ko'p qatorli INSERT:**
```sql
INSERT INTO users (name, age) VALUES 
    ('Ali', 25),
    ('Vali', 30),
    ('Guli', 28);
```
Nechta qator qo'shiladi?
- A) 1
- B) 2
- C) 3
- D) Xatolik

---

## 5. WHERE, UPDATE, DELETE

**21. WHERE clause qanday ishlaydi?**
```sql
SELECT * FROM products WHERE price > 100 AND stock < 10;
```
- A) price > 100 YOKI stock < 10
- B) price > 100 VA stock < 10
- C) Faqat price > 100
- D) Faqat stock < 10

**22. UPDATE statement:**
```sql
CREATE TABLE employees (id INTEGER, salary REAL);
INSERT INTO employees VALUES (1, 1000), (2, 1500);
UPDATE employees SET salary = salary * 1.1 WHERE id = 1;
SELECT salary FROM employees WHERE id = 1;
```
- A) 1000
- B) 1100
- C) 1500
- D) 1650

**23. DELETE vs DROP farqi nima?**
- A) DELETE jadvalni o'chiradi
- B) DROP qatorlarni o'chiradi
- C) DELETE qatorlarni, DROP jadvalni o'chiradi
- D) Farqi yo'q

**24. WHERE siz UPDATE:**
```sql
UPDATE products SET price = 0;
```
Bu nima qiladi?
- A) Xatolik beradi
- B) Hech narsa qilmaydi
- C) BARCHA qatorlardagi price ni 0 qiladi
- D) Faqat birinchi qatorni yangilaydi

**25. DELETE bilan murakkab shart:**
```sql
DELETE FROM orders WHERE total < 50 OR status = 'cancelled';
```
- A) total < 50 bo'lgan qatorlar
- B) status = 'cancelled' bo'lgan qatorlar
- C) Ikkalasidan biri to'g'ri bo'lgan qatorlar
- D) Ikkalasi ham to'g'ri bo'lgan qatorlar

---

## 6. LIMIT, ORDER BY

**26. LIMIT nima uchun ishlatiladi?**
- A) Ma'lumotlarni saralash uchun
- B) Natijalar sonini cheklash uchun
- C) Ma'lumotlarni filtrlash uchun
- D) Ma'lumotlarni o'chirish uchun

**27. ORDER BY ASC va DESC:**
```sql
SELECT name FROM students ORDER BY age DESC LIMIT 3;
```
Bu query nima qiladi?
- A) Eng yosh 3 ta talabani oladi
- B) Eng katta 3 ta talabani oladi
- C) Barcha talabalarni oladi
- D) Tasodifiy 3 ta talabani oladi

**28. OFFSET bilan LIMIT:**
```sql
SELECT * FROM products ORDER BY id LIMIT 5 OFFSET 10;
```
- A) Birinchi 5 ta mahsulot
- B) 11-15 mahsulotlar
- C) 10-15 mahsulotlar
- D) Oxirgi 5 ta mahsulot

**29. Ko'p ustunli ORDER BY:**
```sql
SELECT * FROM employees ORDER BY department ASC, salary DESC;
```
- A) Faqat department bo'yicha
- B) Faqat salary bo'yicha
- C) Birinchi department, keyin salary bo'yicha
- D) Xatolik

**30. NULL qiymatlar ORDER BY da:**
```sql
SELECT name FROM users ORDER BY last_login;
```
NULL last_login qayerda bo'ladi?
- A) Boshida
- B) Oxirida
- C) O'rtada
- D) Ko'rinmaydi

---

## 7. CHECK va DEFAULT

**31. CHECK constraint nima qiladi?**
- A) Ma'lumotni tekshiradi
- B) Ma'lumotni o'zgartiradi
- C) Ma'lumotni o'chiradi
- D) Ma'lumotni nusxalaydi

**32. CHECK bilan jadval yaratish:**
```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    price REAL CHECK(price > 0),
    stock INTEGER CHECK(stock >= 0)
);
INSERT INTO products VALUES (1, -10, 5);
```
- A) Muvaffaqiyatli
- B) Xatolik: price CHECK constraint
- C) Xatolik: stock CHECK constraint
- D) Xatolik: PRIMARY KEY

**33. DEFAULT qiymat:**
```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    status TEXT DEFAULT 'pending',
    total REAL
);
INSERT INTO orders (id, total) VALUES (1, 100);
SELECT status FROM orders WHERE id = 1;
```
- A) NULL
- B) 'pending'
- C) ''
- D) 'completed'

**34. Murakkab CHECK constraint:**
```sql
CREATE TABLE employees (
    age INTEGER CHECK(age >= 18 AND age <= 65),
    salary REAL CHECK(salary > 0)
);
INSERT INTO employees VALUES (70, 5000);
```
- A) Muvaffaqiyatli
- B) Xatolik: age constraint
- C) Xatolik: salary constraint
- D) Xatolik: ikkalasi ham

**35. DEFAULT CURRENT_TIMESTAMP:**
```sql
CREATE TABLE logs (
    id INTEGER PRIMARY KEY,
    message TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);
```
created_at avtomatik to'ldiriladi?
- A) Ha
- B) Yo'q
- C) Ba'zan
- D) Faqat UPDATE da

---

## 8. GROUP BY, HAVING, Agregat Funksiyalar

**36. COUNT(*) nima qiladi?**
```sql
SELECT COUNT(*) FROM users WHERE age > 18;
```
- A) Barcha ustunlarni sanaydi
- B) Yoshi 18 dan katta foydalanuvchilar sonini qaytaradi
- C) 18 ni qaytaradi
- D) Xatolik

**37. GROUP BY bilan AVG:**
```sql
CREATE TABLE sales (product TEXT, amount REAL);
INSERT INTO sales VALUES ('A', 100), ('A', 150), ('B', 200);
SELECT product, AVG(amount) FROM sales GROUP BY product;
```
A uchun AVG nima?
- A) 100
- B) 125
- C) 150
- D) 250

**38. HAVING vs WHERE:**
- A) HAVING GROUP BY dan oldin
- B) WHERE GROUP BY dan keyin
- C) HAVING GROUP BY dan keyin, WHERE dan oldin
- D) Farqi yo'q

**39. SUM va COUNT birgalikda:**
```sql
SELECT category, SUM(price), COUNT(*) 
FROM products 
GROUP BY category;
```
Bu query nima qaytaradi?
- A) Har bir kategoriya uchun umumiy narx va mahsulotlar soni
- B) Faqat umumiy narx
- C) Faqat mahsulotlar soni
- D) Xatolik

**40. HAVING bilan filtrlash:**
```sql
SELECT department, AVG(salary) as avg_sal
FROM employees
GROUP BY department
HAVING avg_sal > 5000;
```
- A) O'rtacha maosh 5000 dan katta bo'lgan departmentlar
- B) Barcha departmentlar
- C) Maoshi 5000 dan katta xodimlar
- D) Xatolik

**41. MIN va MAX:**
```sql
SELECT MIN(price), MAX(price) FROM products;
```
- A) Eng arzon va eng qimmat mahsulot narxi
- B) Faqat eng arzon
- C) Faqat eng qimmat
- D) O'rtacha narx

**42. GROUP BY bo'lmagan agregat:**
```sql
SELECT AVG(age) FROM users;
```
- A) Xatolik
- B) Har bir foydalanuvchining yoshi
- C) Barcha foydalanuvchilarning o'rtacha yoshi
- D) NULL

---

## 9. FOREIGN KEY va ON DELETE/UPDATE

**43. FOREIGN KEY nima?**
- A) Asosiy kalit
- B) Boshqa jadvaldagi PRIMARY KEY ga havola
- C) Noyob qiymat
- D) NULL bo'lmaydigan qiymat

**44. FOREIGN KEY yaratish:**
```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```
user_id nimaga ishora qiladi?
- A) orders jadvalidagi id ga
- B) users jadvalidagi id ga
- C) Hech narsaga
- D) Xatolik

**45. ON DELETE CASCADE nima qiladi?**
```sql
CREATE TABLE comments (
    id INTEGER PRIMARY KEY,
    post_id INTEGER,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE
);
```
- A) Post o'chirilsa, commentlar qoladi
- B) Post o'chirilsa, commentlar ham o'chiriladi
- C) Comment o'chirilsa, post o'chiriladi
- D) Hech narsa bo'lmaydi

**46. ON UPDATE SET NULL:**
```sql
FOREIGN KEY (category_id) REFERENCES categories(id) ON UPDATE SET NULL
```
Category ID o'zgarsa nima bo'ladi?
- A) Xatolik
- B) Mahsulotlar o'chiriladi
- C) category_id NULL bo'ladi
- D) Hech narsa

**47. FOREIGN KEY constraint buzilish:**
```sql
CREATE TABLE orders (user_id INTEGER, 
    FOREIGN KEY (user_id) REFERENCES users(id));
INSERT INTO orders VALUES (999);
```
users da 999 ID yo'q:
- A) Muvaffaqiyatli
- B) Xatolik: FOREIGN KEY constraint
- C) user_id NULL bo'ladi
- D) Avtomatik user yaratadi

**48. ON DELETE RESTRICT:**
- A) Parent o'chirilsa, child ham o'chiriladi
- B) Parent o'chirilishiga yo'l qo'ymaydi (child mavjud bo'lsa)
- C) Child ni NULL qiladi
- D) Hech narsa qilmaydi

---

## 10. INNER, LEFT, RIGHT JOIN

**49. INNER JOIN nima qiladi?**
- A) Barcha qatorlarni qaytaradi
- B) Faqat mos kelgan qatorlarni qaytaradi
- C) Faqat birinchi jadval qatorlarini qaytaradi
- D) Faqat ikkinchi jadval qatorlarini qaytaradi

**50. LEFT JOIN natijasi:**
```sql
users: id=1,2,3
orders: user_id=1,1,2
SELECT users.id, COUNT(orders.id) 
FROM users 
LEFT JOIN orders ON users.id = orders.user_id 
GROUP BY users.id;
```
id=3 uchun COUNT nima?
- A) NULL
- B) 0
- C) 1
- D) Natijada yo'q

**51. INNER JOIN bilan filtrlash:**
```sql
SELECT students.name, courses.title
FROM students
INNER JOIN enrollments ON students.id = enrollments.student_id
INNER JOIN courses ON enrollments.course_id = courses.id
WHERE courses.credits > 3;
```
Bu query nima qaytaradi?
- A) Barcha talabalar
- B) 3+ kredit kurslarga yozilgan talabalar
- C) Barcha kurslar
- D) Xatolik

**52. LEFT JOIN vs RIGHT JOIN:**
- A) Bir xil
- B) LEFT chap jadvalni, RIGHT o'ng jadvalni to'liq qaytaradi
- C) LEFT o'ng, RIGHT chap jadvalni qaytaradi
- D) Ikkalasi ham INNER JOIN

**53. JOIN bo'lmagan SELECT:**
```sql
SELECT * FROM users, orders;
```
Bu nima yaratadi?
- A) INNER JOIN
- B) LEFT JOIN
- C) CROSS JOIN (kartezian ko'paytma)
- D) Xatolik

**54. Self JOIN:**
```sql
SELECT e1.name as Employee, e2.name as Manager
FROM employees e1
JOIN employees e2 ON e1.manager_id = e2.id;
```
Bu query nimani topadi?
- A) Barcha xodimlar
- B) Xodim va ularning menejerlarini
- C) Faqat menejerlar
- D) Xatolik

---

## 11. Murakkab Amaliy Misollar

**55. Subquery bilan SELECT:**
```sql
SELECT name FROM users 
WHERE id IN (SELECT user_id FROM orders WHERE total > 1000);
```
Bu query nima qiladi?
- A) Barcha userlarni qaytaradi
- B) 1000+ buyurtma bergan userlarni qaytaradi
- C) Barcha buyurtmalarni qaytaradi
- D) Xatolik

**56. CASE WHEN:**
```sql
SELECT name,
    CASE 
        WHEN age < 18 THEN 'Minor'
        WHEN age >= 18 AND age < 65 THEN 'Adult'
        ELSE 'Senior'
    END as category
FROM users;
```
age=25 uchun category nima?
- A) 'Minor'
- B) 'Adult'
- C) 'Senior'
- D) NULL

**57. DISTINCT:**
```sql
SELECT DISTINCT city FROM customers;
```
Bu nima qiladi?
- A) Barcha shaharlarni dublikat bilan
- B) Noyob shaharlarni
- C) Shaharlar sonini
- D) Xatolik

**58. LIKE operatori:**
```sql
SELECT * FROM products WHERE name LIKE '%phone%';
```
Bu query qaysi mahsulotlarni topadi?
- A) Faqat 'phone'
- B) 'phone' bilan boshlanuvchilar
- C) Tarkibida 'phone' bo'lganlar
- D) 'phone' bilan tugaydigan

**59. BETWEEN:**
```sql
SELECT * FROM orders WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';
```
- A) Faqat 2024-01-01
- B) Faqat 2024-12-31
- C) 2024 yildagi barcha buyurtmalar
- D) Ikkalasidan tashqari

**60. UNION:**
```sql
SELECT name FROM students
UNION
SELECT name FROM teachers;
```
- A) Barcha nomlar dublikat bilan
- B) Faqat talabalar
- C) Faqat o'qituvchilar
- D) Noyob nomlar (dublikatsiz)

---

## 12. Index va Optimallashtirish

**61. INDEX nima uchun ishlatiladi?**
- A) Ma'lumotlarni o'chirish uchun
- B) Qidiruv tezligini oshirish uchun
- C) Ma'lumotlarni yangilash uchun
- D) Jadval yaratish uchun

**62. INDEX yaratish:**
```sql
CREATE INDEX idx_email ON users(email);
```
Bu nima qiladi?
- A) email ustunini o'chiradi
- B) email ustuniga tezkor qidiruv uchun index qo'shadi
- C) email ni PRIMARY KEY qiladi
- D) Xatolik

**63. INDEX ning kamchiligi:**
- A) SELECT tezroq
- B) INSERT/UPDATE sekinroq
- C) Xotira tejaydi
- D) Hech qanday kamchilik yo'q

**64. UNIQUE INDEX:**
```sql
CREATE UNIQUE INDEX idx_username ON users(username);
```
- A) username dublikat bo'lishi mumkin
- B) username noyob bo'lishi kerak
- C) INDEX yaratmaydi
- D) Xatolik

---

## 13. Transaction va Data Integrity

**65. Transaction nima?**
- A) Bitta SQL buyrug'i
- B) Bir nechta operatsiyalarning mantiqiy guruhi
- C) Faqat SELECT query
- D) Jadval yaratish

**66. COMMIT va ROLLBACK:**
```sql
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```
COMMIT nima qiladi?
- A) O'zgarishlarni bekor qiladi
- B) O'zgarishlarni saqlaydi
- C) Transactionni boshlaydi
- D) Xatolik

**67. ROLLBACK qachon ishlatiladi?**
- A) O'zgarishlarni saqlash uchun
- B) Xatolik yuz berganda o'zgarishlarni bekor qilish uchun
- C) Transaction boshlash uchun
- D) Ma'lumot qo'shish uchun

**68. ACID xususiyatlari:**
- A) Atomicity, Consistency, Isolation, Durability
- B) Add, Create, Insert, Delete
- C) Automatic, Complete, Instant, Direct
- D) All, Clear, Important, Data

---

## 14. Qo'shimcha Murakkab Misollar

**69. Nested SELECT bilan UPDATE:**
```sql
UPDATE products 
SET price = price * 1.1 
WHERE category_id IN (
    SELECT id FROM categories WHERE name = 'Electronics'
);
```
Bu query nima qiladi?
- A) Barcha mahsulotlar narxini oshiradi
- B) Faqat Electronics kategoriyasidagi mahsulotlar narxini 10% oshiradi
- C) Categories jadvalni yangilaydi
- D) Xatolik

**70. Murakkab JOIN va AGGREGATE:**
```sql
SELECT c.name, COUNT(o.id) as order_count, SUM(o.total) as total_sales
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id
HAVING order_count > 5
ORDER BY total_sales DESC
LIMIT 10;
```
Bu query nima topadi?
- A) Barcha mijozlar
- B) Eng ko'p buyurtma bergan 10 ta mijoz (5+)
- C) Eng kam buyurtma bergan mijozlar
- D) Xatolik

---




