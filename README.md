# book-heaven
Сайт книжкової бібліотеки
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <title>Книжковий Рай</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f5f5f5;
        }

        header {
            background: #4a6fa5;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background: #333;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
        }

        section {
            padding: 40px;
        }

        .books {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }

        .book {
            background: white;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        footer {
            background: #4a6fa5;
            color: white;
            text-align: center;
            padding: 20px;
        }

        .subscribe input {
            padding: 10px;
            width: 250px;
        }

        .subscribe button {
            padding: 10px;
            background: #333;
            color: white;
            border: none;
        }
    </style>
</head>
<body>

<header>
    <h1>📚 Книжковий Рай</h1>
    <p>Світ знань і натхнення</p>
</header>

<nav>
    <a href="#about">Про нас</a>
    <a href="#books">Книги</a>
    <a href="#subscribe">Підписка</a>
</nav>

<section id="about">
    <h2>Про бібліотеку</h2>
    <p>Ласкаво просимо до "Книжкового Раю" — місця, де кожна книга відкриває новий світ!</p>
</section>

<section id="books">
    <h2>Каталог книг</h2>
    <div class="books">
        <div class="book">
            <h3>1984</h3>
            <p>Джордж Орвелл</p>
        </div>
        <div class="book">
            <h3>Кобзар</h3>
            <p>Тарас Шевченко</p>
        </div>
        <div class="book">
            <h3>Майстер і Маргарита</h3>
            <p>Михайло Булгаков</p>
        </div>
    </div>
</section>

<section id="subscribe">
    <h2>Підписка на новини</h2>
    <div class="subscribe">
        <input type="email" id="email" placeholder="Ваш email">
        <button onclick="subscribe()">Підписатися</button>
    </div>
    <p id="message"></p>
</section>

<footer>
    <p>© 2026 Книжковий Рай</p>
</footer>

<script>
function subscribe() {
    const email = document.getElementById('email').value;
    const message = document.getElementById('message');

    if(email.includes('@')) {
        message.textContent = "Дякуємо за підписку!";
        message.style.color = "green";
    } else {
        message.textContent = "Введіть коректний email.";
        message.style.color = "red";
    }
}
</script>

</body>
</html>
