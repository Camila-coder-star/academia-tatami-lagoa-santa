# Academia Tatami Lagoa Santa

Site institucional da Academia de Lutas Tatami — Dojô Lagoa Santa, MG.

Judô, Muay Thai e Jiu-Jitsu em Lagoa Santa – MG.

## O que tem no site

- Apresentação da academia
- Modalidades: Judô, Muay Thai e Jiu-Jitsu
- Grade de horários
- Agendamento de aula experimental pelo WhatsApp
- Planos pelo WhatsApp
- Localização com rota no Google Maps
- Instagram oficial: [@tatamilagoasanta](https://www.instagram.com/tatamilagoasanta)
- WhatsApp oficial: (31) 98105-5931
- Endereço: Rua José Avelino Silva, 10A, Bela Vista, Lagoa Santa – MG, CEP 33239-310

## Como funciona

É um site estático, em um único arquivo `index.html`, com imagens e estilos embutidos.
Não precisa de servidor, banco de dados ou instalação para abrir.

O agendamento de aula experimental monta a mensagem com modalidade, dia, horário,
nome e telefone, e direciona para o WhatsApp da academia. Nenhum dado fica salvo no site.

## Como publicar

### Opção 1 — GitHub Pages (gratuito)

1. Crie um repositório público no GitHub, por exemplo `academia-tatami-lagoa-santa`.
2. Envie os arquivos `index.html` e `README.md` para a raiz do repositório.
3. No repositório, vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
5. Salve. O GitHub gera um link no formato `https://SEU-USUARIO.github.io/academia-tatami-lagoa-santa/`.

### Opção 2 — Netlify conectado ao GitHub (recomendado)

1. Suba este projeto para um repositório no GitHub, como acima.
2. No Netlify, abra o projeto `tatamilagoasanta` ou crie um novo a partir do repositório.
3. Conecte o repositório do GitHub.
4. A cada atualização enviada ao GitHub, o Netlify publica automaticamente no mesmo link.

Link atual no Netlify: https://tatamilagoasanta.netlify.app/

## Atualizar o site

Substitua o `index.html` pela versão nova e envie a alteração ao GitHub.
Se o Netlify estiver conectado ao repositório, a publicação é automática.
Se estiver no GitHub Pages, a atualização também entra no ar após o envio.
