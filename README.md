# Alfa Clientes

Sistema online de organização de clientes da Alfa Comunicação, preparado para armazenamento no GitHub e publicação contínua pelo Netlify.

## Funções principais

- Cadastro e briefing de clientes.
- Fotos enviadas pelos clientes.
- Usuários Administrador, Gerente, Atendente, Projetista, Vendedor externo e Orçamentista.
- Direcionamento de colaboradores.
- Tarefas e pop-ups recorrentes até a conclusão.
- Tempo de espera do cliente.
- Cronômetros de projeto e orçamento.
- Agenda de visitas comerciais.
- Urgência e cobrança por cliente.
- Relatórios e gráficos.
- Integração opcional com WhatsApp Cloud API.

## Estrutura

```text
public/                    Interface, JavaScript e CSS
src/api.mjs                Código-fonte da API
scripts/build.mjs          Empacotamento da função
netlify/database/          Migrações do banco
netlify/functions/         Função gerada no build
netlify.toml               Configuração de publicação
package.json               Dependências e comando de build
```

## Publicar o código no GitHub

1. Crie um repositório vazio no GitHub.
2. Extraia este pacote no computador.
3. Envie todos os arquivos e pastas para a raiz do repositório.
4. Não envie o ZIP dentro do repositório.
5. Confirme o commit na branch `main`.

Também é possível usar GitHub Desktop para publicar toda a pasta sem perder a estrutura dos diretórios.

## Colocar o sistema online pelo Netlify

1. No Netlify, escolha a opção para importar um projeto existente.
2. Conecte sua conta do GitHub.
3. Selecione o repositório do Alfa Clientes.
4. O Netlify deve ler automaticamente o arquivo `netlify.toml`.
5. Confirme estas configurações caso sejam solicitadas:
   - Build command: `npm run build`
   - Publish directory: `public`
   - Functions directory: `netlify/functions`
6. Crie ou conecte o Netlify Database ao projeto.
7. Publique o site.

A publicação pelo GitHub é importante porque o Netlify executará o build e instalará as dependências. Isso evita o erro `Cannot find package '@netlify/database'` ocorrido no upload manual.

## GitHub Pages

GitHub Pages sozinho publica apenas a interface estática. Este sistema precisa de API, banco de dados e armazenamento de fotos; por isso, o repositório deve ser conectado ao Netlify ou a outro serviço compatível com funções e Postgres.

## CSS

O CSS completo está em:

```text
public/styles.css
```

Há também uma cópia direta na raiz:

```text
alfa-clientes.css
```

Consulte `GUIA_DO_CSS.md` para alterar a paleta.

## Variáveis opcionais do WhatsApp

Copie `.env.example` apenas para referência. No ambiente online, configure os valores diretamente nas variáveis do Netlify e nunca publique tokens no GitHub.

## Segurança

- Não coloque senhas, tokens ou chaves no repositório.
- Use repositório privado caso o código seja de uso interno.
- Crie o primeiro Administrador somente depois de o banco estar conectado.
