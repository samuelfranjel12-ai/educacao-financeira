<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Educação Financeira</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f4f7fb;
      color: #17202a;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #17202a, #34495e);
      color: white;
      padding: 25px 7%;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    nav strong {
      font-size: 22px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 18px;
      font-weight: bold;
    }

    .hero {
      padding: 70px 7%;
      background: linear-gradient(135deg, #17202a, #34495e);
      color: white;
    }

    .hero-content {
      max-width: 850px;
      margin: auto;
    }

    .tag {
      display: inline-block;
      background: rgba(255,255,255,.15);
      padding: 8px 15px;
      border-radius: 30px;
      margin-bottom: 15px;
    }

    h1 {
      font-size: clamp(40px, 8vw, 70px);
      line-height: 1.05;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 20px;
      max-width: 700px;
    }

    .btn {
      display: inline-block;
      margin-top: 25px;
      padding: 14px 22px;
      border: 0;
      border-radius: 10px;
      background: #ffffff;
      color: #17202a;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      text-decoration: none;
    }

    section {
      padding: 55px 7%;
    }

    .container {
      max-width: 1000px;
      margin: auto;
    }

    h2 {
      font-size: 32px;
      margin-bottom: 25px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      padding: 25px;
      border-radius: 16px;
      box-shadow: 0 5px 20px rgba(0,0,0,.08);
    }

    .card h3 {
      margin-bottom: 10px;
    }

    .icon {
      font-size: 35px;
      margin-bottom: 10px;
    }

    .formbox {
      max-width: 550px;
      margin: auto;
      background: white;
      padding: 30px;
      border-radius: 18px;
      box-shadow: 0 5px 25px rgba(0,0,0,.08);
    }

    label {
      display: block;
      margin-top: 18px;
      margin-bottom: 7px;
      font-weight: bold;
    }

    input {
      width: 100%;
      padding: 14px;
      border: 1px solid #ccd3da;
      border-radius: 10px;
      font-size: 16px;
    }

    .formbox .btn {
      width: 100%;
      background: #17202a;
      color: white;
    }

    .message {
      margin-top: 15px;
      padding: 12px;
      border-radius: 10px;
      display: none;
    }

    .success {
      display: block;
      background: #dff5e5;
      color: #176b2c;
    }

    .error {
      display: block;
      background: #ffe1e1;
      color: #9b1c1c;
    }

    .calculator {
      max-width: 550px;
      margin: auto;
      background: white;
      padding: 30px;
      border-radius: 18px;
      box-shadow: 0 5px 25px rgba(0,0,0,.08);
    }

    .result {
      margin-top: 20px;
      padding: 18px;
      background: #f0f4f8;
      border-radius: 10px;
      font-size: 20px;
      font-weight: bold;
    }

    footer {
      background: #17202a;
      color: white;
      text-align: center;
      padding: 30px;
    }

    @media (max-width: 600px) {
      nav {
        flex-direction: column;
        align-items: flex-start;
      }

      nav a {
        margin-left: 0;
        margin-right: 15px;
      }

      .hero {
        padding-top: 50px;
      }

      section {
        padding: 40px 5%;
      }
    }
  </style>
</head>

<body>

  <header>
    <nav>
      <strong>💰 EducaFin</strong>

      <div>
        <a href="#inicio">Início</a>
        <a href="#conteudos">Conteúdos</a>
        <a href="#calculadora">Calculadora</a>
        <a href="#cadastro">Cadastro</a>
      </div>
    </nav>
  </header>

  <main>

    <section class="hero" id="inicio">
      <div class="hero-content">

        <span class="tag">📚 Educação Financeira</span>

        <h1>Aprenda a cuidar melhor do seu dinheiro.</h1>

        <p>
          Aprenda conceitos importantes sobre organização financeira,
          economia, planejamento e consumo consciente.
        </p>

        <a href="#cadastro" class="btn">
          Começar agora
        </a>

      </div>
    </section>


    <section id="conteudos">
      <div class="container">

        <h2>📖 O que você vai aprender?</h2>

        <div class="cards">

          <div class="card">
            <div class="icon">💰</div>
            <h3>Organização financeira</h3>
            <p>
              Aprenda a organizar seus ganhos, gastos e objetivos.
            </p>
          </div>

          <div class="card">
            <div class="icon">🎯</div>
            <h3>Planejamento</h3>
            <p>
              Entenda como criar metas e planejar seus gastos.
            </p>
          </div>

          <div class="card">
            <div class="icon">🛒</div>
            <h3>Consumo consciente</h3>
            <p>
              Aprenda a diferenciar necessidades de desejos.
            </p>
          </div>

          <div class="card">
            <div class="icon">📈</div>
            <h3>Investimentos</h3>
            <p>
              Conheça conceitos básicos sobre como o dinheiro pode crescer
              ao longo do tempo.
            </p>
          </div>

        </div>

      </div>
    </section>


    <section id="calculadora">
      <div class="container">

        <h2>🧮 Calculadora de economia</h2>

        <div class="calculator">

          <label for="valor">Quanto você recebe por mês?</label>

          <input
            id="valor"
            type="number"
            min="0"
            placeholder="Ex.: 1000"
          >

          <button class="btn" onclick="calcular()">
            Calcular
          </button>

          <div id="resultado" class="result">
            Digite um valor para começar.
          </div>

        </div>

      </div>
    </section>


    <section id="cadastro">

      <div class="container">

        <h2>📝 Faça seu cadastro</h2>

        <div class="formbox">

          <form id="cadastroForm">

            <label for="nome">
              Nome
            </label>

            <input
              id="nome"
              name="nome"
              type="text"
              required
              placeholder="Seu nome"
            >


            <label for="email">
              E-mail
            </label>

            <input
              id="email"
              name="email"
              type="email"
              required
              placeholder="seuemail@exemplo.com"
            >


            <label for="senha">
              Crie uma senha
            </label>

            <input
              id="senha"
              name="senha"
              type="password"
              required
              minlength="6"
              placeholder="Mínimo de 6 caracteres"
            >


            <button
              class="btn"
              type="submit"
            >
              Continuar
            </button>

            <div id="mensagem" class="message"></div>

          </form>

        </div>

      </div>

    </section>

  </main>


  <footer>
    <p>💰 EducaFin — Aprenda Educação Financeira</p>
    <p>© 2026</p>
  </footer>


  <script>

    // Cadastro demonstrativo local
    document
      .getElementById("cadastroForm")
      .addEventListener("submit", function(event) {

        event.preventDefault();

        const nome =
          document.getElementById("nome").value.trim();

        const email =
          document.getElementById("email").value.trim();

        const senha =
          document.getElementById("senha").value;

        const mensagem =
          document.getElementById("mensagem");


        if (senha.length < 6) {

          mensagem.className = "message error";

          mensagem.textContent =
            "A senha precisa ter pelo menos 6 caracteres.";

          return;
        }


        /*
          Este é um cadastro demonstrativo.
          Não é um sistema de autenticação real.
        */

        localStorage.setItem(
          "educafin_nome",
          nome
        );

        localStorage.setItem(
          "educafin_email",
          email
        );


        mensagem.className = "message success";

        mensagem.textContent =
          "✅ Cadastro realizado! Bem-vindo(a), " +
          nome + "!";


        document.getElementById("cadastroForm").reset();

      });


    // Calculadora
    function calcular() {

      const valor =
        Number(document.getElementById("valor").value);

      const resultado =
        document.getElementById("resultado");


      if (!valor || valor <= 0) {

        resultado.textContent =
          "Digite um valor maior que zero.";

        return;
      }


      const economia =
        valor * 0.10;

      const restante =
        valor - economia;


      resultado.innerHTML =
        "💡 Se você separar 10%: <br><br>" +
        "Economia: R$ " +
        economia.toFixed(2).replace(".", ",") +
        "<br>" +
        "Restante: R$ " +
        restante.toFixed(2).replace(".", ",");

    }

  </script>

</body>
</html><!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Educação Financeira</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f4f7fb;
      color: #17202a;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #17202a, #34495e);
      color: white;
      padding: 25px 7%;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    nav strong {
      font-size: 22px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 18px;
      font-weight: bold;
    }

    .hero {
      padding: 70px 7%;
      background: linear-gradient(135deg, #17202a, #34495e);
      color: white;
    }

    .hero-content {
      max-width: 850px;
      margin: auto;
    }

    .tag {
      display: inline-block;
      background: rgba(255,255,255,.15);
      padding: 8px 15px;
      border-radius: 30px;
      margin-bottom: 15px;
    }

    h1 {
      font-size: clamp(40px, 8vw, 70px);
      line-height: 1.05;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 20px;
      max-width: 700px;
    }

    .btn {
      display: inline-block;
      margin-top: 25px;
      padding: 14px 22px;
      border: 0;
      border-radius: 10px;
      background: #ffffff;
      color: #17202a;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      text-decoration: none;
    }

    section {
      padding: 55px 7%;
    }

    .container {
      max-width: 1000px;
      margin: auto;
    }

    h2 {
      font-size: 32px;
      margin-bottom: 25px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      padding: 25px;
      border-radius: 16px;
      box-shadow: 0 5px 20px rgba(0,0,0,.08);
    }

    .card h3 {
      margin-bottom: 10px;
    }

    .icon {
      font-size: 35px;
      margin-bottom: 10px;
    }

    .formbox {
      max-width: 550px;
      margin: auto;
      background: white;
      padding: 30px;
      border-radius: 18px;
      box-shadow: 0 5px 25px rgba(0,0,0,.08);
    }

    label {
      display: block;
      margin-top: 18px;
      margin-bottom: 7px;
      font-weight: bold;
    }

    input {
      width: 100%;
      padding: 14px;
      border: 1px solid #ccd3da;
      border-radius: 10px;
      font-size: 16px;
    }

    .formbox .btn {
      width: 100%;
      background: #17202a;
      color: white;
    }

    .message {
      margin-top: 15px;
      padding: 12px;
      border-radius: 10px;
      display: none;
    }

    .success {
      display: block;
      background: #dff5e5;
      color: #176b2c;
    }

    .error {
      display: block;
      background: #ffe1e1;
      color: #9b1c1c;
    }

    .calculator {
      max-width: 550px;
      margin: auto;
      background: white;
      padding: 30px;
      border-radius: 18px;
      box-shadow: 0 5px 25px rgba(0,0,0,.08);
    }

    .result {
      margin-top: 20px;
      padding: 18px;
      background: #f0f4f8;
      border-radius: 10px;
      font-size: 20px;
      font-weight: bold;
    }

    footer {
      background: #17202a;
      color: white;
      text-align: center;
      padding: 30px;
    }

    @media (max-width: 600px) {
      nav {
        flex-direction: column;
        align-items: flex-start;
      }

      nav a {
        margin-left: 0;
        margin-right: 15px;
      }

      .hero {
        padding-top: 50px;
      }

      section {
        padding: 40px 5%;
      }
    }
  </style>
</head>

<body>

  <header>
    <nav>
      <strong>💰 EducaFin</strong>

      <div>
        <a href="#inicio">Início</a>
        <a href="#conteudos">Conteúdos</a>
        <a href="#calculadora">Calculadora</a>
        <a href="#cadastro">Cadastro</a>
      </div>
    </nav>
  </header>

  <main>

    <section class="hero" id="inicio">
      <div class="hero-content">

        <span class="tag">📚 Educação Financeira</span>

        <h1>Aprenda a cuidar melhor do seu dinheiro.</h1>

        <p>
          Aprenda conceitos importantes sobre organização financeira,
          economia, planejamento e consumo consciente.
        </p>

        <a href="#cadastro" class="btn">
          Começar agora
        </a>

      </div>
    </section>


    <section id="conteudos">
      <div class="container">

        <h2>📖 O que você vai aprender?</h2>

        <div class="cards">

          <div class="card">
            <div class="icon">💰</div>
            <h3>Organização financeira</h3>
            <p>
              Aprenda a organizar seus ganhos, gastos e objetivos.
            </p>
          </div>

          <div class="card">
            <div class="icon">🎯</div>
            <h3>Planejamento</h3>
            <p>
              Entenda como criar metas e planejar seus gastos.
            </p>
          </div>

          <div class="card">
            <div class="icon">🛒</div>
            <h3>Consumo consciente</h3>
            <p>
              Aprenda a diferenciar necessidades de desejos.
            </p>
          </div>

          <div class="card">
            <div class="icon">📈</div>
            <h3>Investimentos</h3>
            <p>
              Conheça conceitos básicos sobre como o dinheiro pode crescer
              ao longo do tempo.
            </p>
          </div>

        </div>

      </div>
    </section>


    <section id="calculadora">
      <div class="container">

        <h2>🧮 Calculadora de economia</h2>

        <div class="calculator">

          <label for="valor">Quanto você recebe por mês?</label>

          <input
            id="valor"
            type="number"
            min="0"
            placeholder="Ex.: 1000"
          >

          <button class="btn" onclick="calcular()">
            Calcular
          </button>

          <div id="resultado" class="result">
            Digite um valor para começar.
          </div>

        </div>

      </div>
    </section>


    <section id="cadastro">

      <div class="container">

        <h2>📝 Faça seu cadastro</h2>

        <div class="formbox">

          <form id="cadastroForm">

            <label for="nome">
              Nome
            </label>

            <input
              id="nome"
              name="nome"
              type="text"
              required
              placeholder="Seu nome"
            >


            <label for="email">
              E-mail
            </label>

            <input
              id="email"
              name="email"
              type="email"
              required
              placeholder="seuemail@exemplo.com"
            >


            <label for="senha">
              Crie uma senha
            </label>

            <input
              id="senha"
              name="senha"
              type="password"
              required
              minlength="6"
              placeholder="Mínimo de 6 caracteres"
            >


            <button
              class="btn"
              type="submit"
            >
              Continuar
            </button>

            <div id="mensagem" class="message"></div>

          </form>

        </div>

      </div>

    </section>

  </main>


  <footer>
    <p>💰 EducaFin — Aprenda Educação Financeira</p>
    <p>© 2026</p>
  </footer>


  <script>

    // Cadastro demonstrativo local
    document
      .getElementById("cadastroForm")
      .addEventListener("submit", function(event) {

        event.preventDefault();

        const nome =
          document.getElementById("nome").value.trim();

        const email =
          document.getElementById("email").value.trim();

        const senha =
          document.getElementById("senha").value;

        const mensagem =
          document.getElementById("mensagem");


        if (senha.length < 6) {

          mensagem.className = "message error";

          mensagem.textContent =
            "A senha precisa ter pelo menos 6 caracteres.";

          return;
        }


        /*
          Este é um cadastro demonstrativo.
          Não é um sistema de autenticação real.
        */

        localStorage.setItem(
          "educafin_nome",
          nome
        );

        localStorage.setItem(
          "educafin_email",
          email
        );


        mensagem.className = "message success";

        mensagem.textContent =
          "✅ Cadastro realizado! Bem-vindo(a), " +
          nome + "!";


        document.getElementById("cadastroForm").reset();

      });


    // Calculadora
    function calcular() {

      const valor =
        Number(document.getElementById("valor").value);

      const resultado =
        document.getElementById("resultado");


      if (!valor || valor <= 0) {

        resultado.textContent =
          "Digite um valor maior que zero.";

        return;
      }


      const economia =
        valor * 0.10;

      const restante =
        valor - economia;


      resultado.innerHTML =
        "💡 Se você separar 10%: <br><br>" +
        "Economia: R$ " +
        economia.toFixed(2).replace(".", ",") +
        "<br>" +
        "Restante: R$ " +
        restante.toFixed(2).replace(".", ",");

    }

  </script>

</body>
</html>
