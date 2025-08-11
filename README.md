<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Made in Mozambique</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f8f8f8;
            color: #333;
        }
        header {
            background-color: white;
            text-align: center;
            padding: 10px;
            border-bottom: 4px solid #006400;
        }
        header img {
            max-height: 100px;
        }
        nav {
            background-color: #006400;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }
        nav a:hover {
            text-decoration: underline;
        }
        section {
            padding: 20px;
            max-width: 1000px;
            margin: auto;
        }
        .produtos {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
        }
        .card {
            background: white;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 0 8px rgba(0,0,0,0.1);
            text-align: center;
        }
        .card img {
            max-width: 100%;
            border-radius: 5px;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <header>
        <img src="logo.png" alt="Made in Mozambique">
    </header>

    <nav>
        <a href="#inicio">Início</a>
        <a href="#sobre">Sobre Nós</a>
        <a href="#produtos">Produtos</a>
        <a href="#contactos">Contactos</a>
    </nav>

    <section id="inicio">
        <h1>Bem-vindo ao Made in Mozambique</h1>
        <p>Promovendo produtos e serviços com orgulho moçambicano!</p>
    </section>

    <section id="sobre">
        <h2>Sobre Nós</h2>
        <p>O "Made in Mozambique" é uma plataforma dedicada a divulgar produtos e serviços feitos no nosso país, apoiando empreendedores e promovendo o orgulho nacional.</p>
    </section>

    <section id="produtos">
        <h2>Produtos & Serviços</h2>
        <div class="produtos">
            <div class="card">
                <img src="produto1.jpg" alt="Produto 1">
                <h3>Produto 1</h3>
                <p>Descrição do produto...</p>
            </div>
            <div class="card">
                <img src="produto2.jpg" alt="Produto 2">
                <h3>Produto 2</h3>
                <p>Descrição do produto...</p>
            </div>
        </div>
    </section>

    <section id="contactos">
        <h2>Contactos</h2>
        <p>Email: exemplo@email.com</p>
        <p>Telefone: +258 84 000 0000</p>
    </section>

    <footer>
        <p>&copy; 2025 Made in Mozambique - Orgulho Moçambicano</p>
    </footer>

</body>
</html>
