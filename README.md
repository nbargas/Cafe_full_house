# 🎸 Café Full House — Rock Bar (Santo André - SP)

Página web institucional, interativa e responsiva desenvolvida para o **Café Full House Rock Bar**, localizado no Centro de Santo André - SP. O projeto apresenta a identidade visual da casa, cardápio digital ilustrado por categorias, galeria interativa, programação semanal, sistema de reservas integrado ao WhatsApp e avaliações de clientes em tempo real via Firebase.

🔗 **Acesse o projeto online:** [https://nbargas.github.io/Cafe_full_house/](https://nbargas.github.io/Cafe_full_house/)

---

## ✨ Funcionalidades Principais

- **Capa Full-Screen Dinâmica:** Banner principal ocupando 100% da tela com carrossel automático e manual de imagens em alta resolução e emblema flutuante da casa (`rei.cafe.png`).
- **Status de Funcionamento em Tempo Real:** Cálculo automático baseado no fuso horário de São Paulo (`America/Sao_Paulo`), indicando se o bar está aberto ou fechado no momento e o próximo horário de abertura.
- **Cardápio Interativo por Categorias:** Filtragem instantânea entre **Drinks Autorais**, **Cervejas & Doses** e **Porções & Comidas**, com fotos, tags de destaque, descrições e preços.
- **Galeria Visual com Lightbox:** Grade fotográfica da atmosfera da casa com visualização ampliada em tela cheia ao clicar.
- **Programação Semanal:** Divulgação das atrações musicais da semana com atalho direto para reserva de mesa por dia/evento.
- **Sistema de Reservas via WhatsApp:** Modal interativo com máscara de telefone, geração de protocolo único (`FH-XXXX`), resumo copiável e redirecionamento automático com mensagem formatada para o WhatsApp oficial do bar.
- **Avaliações Reais em Tempo Real (Cloud Firestore):** Integração com o **Google Firebase Firestore** permitindo que clientes enviem notas (1 a 5 estrelas), categorias e comentários, com cálculo automático da média geral, barras de distribuição e filtros.
- **Conformidade com a LGPD:** Banner de consentimento de cookies com painel de preferências personalizáveis e modal informativo de Política de Privacidade.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 Semântico:** Estruturação acessível e otimizada para SEO.
- **Tailwind CSS (via CDN) & CSS3 Customizado:** Layout responsivo de tela cheia, animações suaves (`@keyframes`), barra de progresso de leitura e efeitos de hover.
- **JavaScript (ES6+):** Manipulação dinâmica do DOM, controle de carrossel, lightbox, verificação de fuso horário, validação de formulários e carregamento dinâmico de módulos.
- **Firebase Firestore:** Banco de dados NoSQL em nuvem para leitura (`onSnapshot`) e gravação (`addDoc`) de avaliações em tempo real.
- **Google Maps Embed & WhatsApp API (`wa.me`):** Localização interativa e atendimento direto para reservas.

---

## 📁 Estrutura de Arquivos

Cafe_full_house/
├── index.html      # Estrutura principal da página, seções e modais
├── style.css       # Animações, transições do slider e estilizações complementares
├── script.js       # Lógica do cardápio, horários, reservas, galeria e Firebase
├── rei.cafe.png    # Logotipo e favicon oficial do Café Full House Rock Bar
└── README.md       # Documentação do projeto
🚀 Como Executar Localmente
Clone este repositório:

Bash
git clone [https://github.com/nbargas/Cafe_full_house.git](https://github.com/nbargas/Cafe_full_house.git)
Acesse a pasta do projeto:

Bash
cd Cafe_full_house
Abra o arquivo index.html diretamente no navegador ou utilize a extensão Live Server no VS Code para visualizar em ambiente local.

📍 Informações do Estabelecimento
Endereço: R. Sen. Flaquer, 684 - Centro, Santo André - SP, 09010-160

Horários de Funcionamento:

Segunda e Terça: Fechado

Quarta e Quinta: 16h às 00h

Sexta-feira: 18h às 01h

Sábado: 16h às 01h

Domingo: 16h às 00h

👨‍💻 Autor
Desenvolvido por Arthur Bargas para a disciplina de Linguagem de Marcações.


-------------------------

### Como adicionar ao GitHub em 3 passos:
1. No VS Code, crie um novo arquivo na raiz do projeto chamado exatamente **`README.md`**.
2. Cole o conteúdo acima e salve (**`Ctrl + S`**).
3. Envie para o GitHub pelo terminal:
   ```bash
   git add README.md
   git commit -m "docs: adiciona README completo do projeto Cafe Full House"
   git push origin main
