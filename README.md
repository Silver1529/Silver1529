# Miguel Bahia

**Engenheiro de software pleno.** Construo produtos web de ponta a ponta com TypeScript, Next.js e NestJS, com foco em automação e engenharia de dados.

Trabalho na Compare Plano de Saúde, estudo Ciência da Computação na UNIP e, pela D20 Software House, faço sites e sistemas para pequenas empresas. Estou disponível para novos projetos.

[Portfólio](https://miguel-silva-tech.vercel.app/) &nbsp;&nbsp; [LinkedIn](https://www.linkedin.com/in/miguel-bahia-30094234b) &nbsp;&nbsp; [miguelbahia0602@gmail.com](mailto:miguelbahia0602@gmail.com)

## No que estou trabalhando agora

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/coinnect-logo-dark.svg">
  <img alt="Coinnect" src="assets/coinnect-logo.svg" width="260">
</picture>

**Um app de finanças pessoais que responde a uma pergunta: quanto ainda posso gastar até o próximo pagamento?**

<a href="https://meu-coinnect.vercel.app">
  <img alt="Coinnect no computador e no celular, com dados fictícios. No computador, a tela inicial mostra o valor livre para gastar, o próximo salário e onde está o dinheiro. No celular, a tela de pagamentos mostra o que deve entrar em janeiro." src="assets/coinnect.webp" width="100%">
</a>

O saldo do banco não conta a história toda. O Coinnect desconta as contas que ainda vão vencer, o dinheiro guardado em caixinhas e os gastos a confirmar, e mostra o que sobra de verdade. Eu criei e uso todo dia, no computador e no Android.

O que há de interessante por dentro:

- **O servidor não lê as suas finanças.** Cada registro é cifrado no aparelho com AES-256-GCM antes do envio, e a senha nunca sai dele: o Argon2id gera uma chave para entrar e outra para abrir o cofre. Por isso, os cálculos rodam no aparelho.
- **O salário segue o calendário brasileiro.** Dá para receber em parcelas, em dia fixo ou no enésimo dia útil, com feriados, horas extras e vale-refeição por dia útil.
- **As regras do dinheiro não dependem de framework.** O domínio é TypeScript puro, em arquitetura hexagonal, e o ESLint barra qualquer importação que quebre essa fronteira.
- **As taxas vêm do Banco Central.** O app acompanha CDI, Selic e IPCA pelas séries oficiais e usa o CDI para simular renda fixa.
- **O visual muda com a época.** Natal, Ano-Novo e Páscoa têm tema próprio, e as animações param para quem prefere movimento reduzido.

Feito com TypeScript, Next.js 16, React 19, Tailwind 4, MongoDB Atlas, Zod e Vitest, em um monorepo Yarn. O app Android usa Capacitor e abre com biometria.

**[Conhecer o Coinnect](https://meu-coinnect.vercel.app)**

## Outros projetos

<a href="https://geosort.onrender.com/">
  <img alt="GeoSort: qual algoritmo organiza mais rápido o catálogo de imagens da Amazônia?" src="assets/geosort.png" width="420">
</a>

**[GeoSort](https://github.com/Silver1529/GeoSort)** compara seis algoritmos de ordenação em C sobre um catálogo de imagens de satélite da Amazônia. Um servidor Node executa o programa compilado, e o painel mostra 120 medições e um mapa 3D em canvas, sem bibliotecas externas. Trabalho de Estrutura de Dados na UNIP. [Ver a demo](https://geosort.onrender.com/)

**[CRUD Dungeon](https://github.com/Silver1529/crud-dungeon)** é um jogo 2D que ensina CRUD: cada ação no mapa vira SQL real em um MySQL na AWS. Feito com Next.js, TypeScript e Kaplay. [Jogar](https://crud-dungeon.vercel.app)

**[SyncRoutine](https://github.com/Silver1529/SyncRoutine-)** registra tempo e performance pessoal, com relatórios do dia ao ano no fuso de quem usa. API em NestJS, painel em Next.js e contratos Zod compartilhados. Em desenvolvimento.

**[Eco Calc](https://pegadasecologicas.vercel.app/)** calcula a pegada de carbono com dados ajustados ao cenário brasileiro, em interface bilíngue. Feito com Next.js e TypeScript.

**[Meu portfólio](https://github.com/Silver1529/meu-portfolio)** documenta a stack projeto a projeto. Feito com Next.js 16, React 19, Tailwind 4 e Motion. [Visitar](https://miguel-silva-tech.vercel.app/)

### Para clientes

**[D20 Software House](https://github.com/Silver1529/D20-Software-House)** abre com um dado de 20 faces em WebGL que cai, quica e sempre para no 20. A posição final é calculada com um quaternion, não por tentativa e erro. Feito com Three.js, React 19 e Vite. [Rolar o dado](https://d20-software-house.vercel.app)

**[Foco Arte](https://github.com/Silver1529/Focos_Arte)** é o site de uma construtora de drywall de São Paulo, com galeria de obras e pedido de orçamento pelo WhatsApp. Feito com Next.js 16, Tailwind 4 e Zod.

**[Iacontábil](https://iacontabil.com.br)** é o site de um escritório de contabilidade digital em que colaborei, com proteção contra spam, e-mails pelo Resend, limite de requisições com Upstash e testes com Playwright.

<details>
<summary>Repositórios menores</summary>
<br>

**[Larry Journey](https://github.com/Silver1529/LL)** é um site de fã que simula a interface de um app no celular. Feito com Vite e Tailwind.

**[JS Treinos](https://github.com/Silver1529/JS-)** reúne exercícios de lógica em JavaScript, com migração para TypeScript.

</details>

## Com o que trabalho

- **Front-end:** TypeScript, React, Next.js, Tailwind, Three.js
- **Back-end:** Node.js, NestJS, Express, Python, C, Selenium
- **Dados:** MongoDB, PostgreSQL, MySQL, Redis, Prisma
- **Infra e testes:** Docker, AWS, Vercel, Linux, Git, GitHub, GitLab, Vitest, Jest

Boa parte do meu dia a dia fica em repositórios privados da empresa. O [portfólio](https://miguel-silva-tech.vercel.app/#experiencia) conta essa parte em detalhe.
