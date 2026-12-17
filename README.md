# Portal Itirapina & Broa

Guia comercial e de utilidades para Itirapina/SP e a região da Represa do Broa: empresas locais, telefones úteis, horários de ônibus, consulta de CEP e previsão do tempo em uma página rápida, pensada para o celular.

**[Acessar o portal](https://portal.flconectadigital.com.br)**

![Portal Itirapina & Broa](assets/og-portal.jpeg)

---

## O problema

Em cidade pequena, a informação está espalhada: o telefone do comércio está num grupo de WhatsApp, o horário do ônibus num papel colado no ponto, e o turista que vem para o Broa não sabe onde comprar ou comer. O portal junta tudo isso num só lugar e dá às empresas locais um canal de divulgação acessível, com planos de destaque pagos.

Projeto real, no ar e com empresas da região cadastradas.

## Funcionalidades

**Para quem visita**
- Guia de empresas com busca por nome, categoria e telefone
- Cards com logo, descrição, Instagram, site/cardápio e botão direto para o WhatsApp
- Empresas em destaque (planos pagos) aparecem primeiro
- Telefones úteis e horários de ônibus
- Consulta de CEP por rua, bairro ou número, com base local da cidade
- Previsão do tempo de 4 dias (Open-Meteo)
- Botão "Anuncie" que abre conversa no WhatsApp com mensagem pronta

**Para quem administra**
- Login pelo Supabase Auth
- Cadastro, edição e exclusão de empresas, com upload de logo
- Plano, status ativo/inativo e prazo de visibilidade do anúncio
- Controle da próxima cobrança, com mensagem de renovação pronta para enviar no WhatsApp

## Arquitetura

```
Navegador (HTML/CSS/JS puro)
   │
   ├── /portal-config.js ──► Node/Express (local) ou função serverless (Vercel)
   │                         gera a configuração a partir das variáveis de ambiente,
   │                         sem chaves fixas no HTML
   │
   └── Supabase
        ├── PostgreSQL (tabela empresas, com Row Level Security)
        ├── Auth (login do administrador)
        └── Storage (logos das empresas)
```

Algumas decisões do projeto:

- **Sem framework no front-end.** A página carrega rápido mesmo em 4G fraco, que é a realidade de boa parte do público.
- **Configuração gerada no servidor.** URL do Supabase, textos, WhatsApp e região vêm de variáveis de ambiente, então o mesmo código pode virar o portal de outra cidade só trocando o `.env`.
- **Segurança no banco, não só na tela.** Visitantes só leem empresas ativas; inserir, editar e excluir exige usuário autenticado, garantido por políticas RLS no PostgreSQL.
- **Proteções no servidor:** Helmet (cabeçalhos de segurança), limite de tentativas de login (`express-rate-limit`) e CORS limitado ao domínio do site (`APP_ORIGIN`).
- **SEO:** `sitemap.xml` e `robots.txt` gerados dinamicamente, além de meta tags Open Graph para o link aparecer bonito no WhatsApp.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Front-end | HTML5, CSS3, JavaScript |
| Back-end | Node.js, Express, funções serverless da Vercel |
| Banco e autenticação | Supabase (PostgreSQL, Auth, Storage, RLS) |
| APIs externas | Open-Meteo |
| Hospedagem | cPanel, Vercel |

## Como rodar localmente

Requisitos: Node.js 18 ou superior.

```bash
git clone https://github.com/fabriciocostacp-svg/portal-agenda-.git
cd portal-agenda-
npm install
cp env.example .env   # preencha SUPABASE_URL e SUPABASE_ANON_KEY
npm start
```

Abra `http://localhost:3000`. Sem as variáveis do Supabase o portal funciona com os dados de demonstração de `data/empresas-demo.json`.

Para configurar o banco, rode no SQL Editor do Supabase o arquivo `supabase-setup-admin-empresas.sql` e crie um usuário administrador em *Authentication → Users*.

## Estrutura

```
├── index.html            página única do portal
├── css/portal.css
├── js/
│   ├── empresas.js       guia, busca, cards e destaques
│   ├── admin.js          painel administrativo
│   ├── cep.js            consulta de CEP
│   ├── clima.js          previsão do tempo
│   └── ...
├── api/                  funções serverless (config, sitemap, robots, admin)
├── data/                 base de CEPs e empresas de demonstração
├── server.js             servidor Express para rodar localmente
└── supabase-*.sql        scripts de criação e migração do banco
```

## Autor

**Fabricio Costa** — desenvolvedor web, [FL Conecta Digital](https://flconectadigital.com.br)
[LinkedIn](https://www.linkedin.com/in/fabricio-costa-b71b293a9) · [GitHub](https://github.com/fabriciocostacp-svg)
