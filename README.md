<p align="center"><img src="assets/logo.svg" alt="Logo da Ficha de Atendimento Veterinário" width="160"></p>

# Ficha de Controle de Atendimento Diário — Clínica Veterinária

> **Descrição:** Tabela virtual gratuita e de código aberto para clínicas veterinárias organizarem os atendimentos do dia e o acolhimento dos tutores. Registra nome do tutor, nome do pet, telefone e o que ele veio fazer, salvando tudo no próprio navegador, sem servidor, sem cadastro e sem custo. Feita em um único arquivo HTML, com CSS e JavaScript puros.

---

## 👩‍⚕️ Como usar (para quem não é programador)

Você **não precisa saber programar** nem instalar nada. É só seguir estes passos:

### 1. Abrir a ficha

Escolha **uma** das duas formas:

- **Pelo link (mais fácil):** abra no navegador o endereço da ficha publicado pela clínica e salve nos favoritos. Pronto, é só clicar no favorito todo dia.
- **Pelo arquivo:** se você recebeu o arquivo `index.html`, dê **dois cliques** nele. Ele abre no navegador (Chrome, Edge ou Firefox), igual a um site. Deixe o arquivo sempre na mesma pasta, por exemplo na Área de Trabalho, e crie um atalho para ele.

### 2. Preencher os atendimentos do dia

A ficha já abre no dia de hoje. Para cada tutor que chegar, preencha uma linha da tabela:

| Campo | O que escrever | Exemplo |
|---|---|---|
| **Nome do tutor** | Nome de quem trouxe o pet | Maria Silva |
| **Telefone** | WhatsApp ou telefone do tutor, com DDD | (88) 99999-0000 |
| **Nome do pet** | Nome do animal | Rex |
| **O que veio fazer / observações** | Motivo da visita | Consulta e vacina |

É só clicar na célula e digitar. **Não precisa apertar botão de salvar**: tudo é guardado automaticamente no navegador enquanto você digita.

### 3. Fazer o acolhimento

Com a tabela preenchida, a pessoa responsável pelo acolhimento usa a coluna de telefone para entrar em contato com cada tutor, por ligação ou WhatsApp, e dar as boas-vindas, confirmar retorno, lembrar de vacina ou o que a clínica combinar.

### 4. Ver os dias anteriores

No topo da ficha há um **calendário**: escolha outra data para ver ou completar a ficha daquele dia. Os dias que já têm registro aparecem como botões de atalho logo abaixo, é só clicar.

### 5. Imprimir ou guardar uma cópia

- **Imprimir:** use o botão de impressão da ficha. Ela sai em folha A4 deitada, igual à ficha de papel.
- **Guardar cópia (backup):** use o botão de exportar para baixar um arquivo **CSV**, que abre no Excel ou no Google Planilhas. Faça isso de tempos em tempos, por exemplo toda sexta-feira, e guarde o arquivo na pasta da clínica.

### ⚠️ Cuidados importantes

- **Use sempre o mesmo computador e o mesmo navegador.** Os dados ficam salvos no cache daquele navegador. Se abrir em outro computador, a tabela estará vazia — não porque apagou, mas porque cada navegador guarda a sua própria cópia.
- **Não limpe o cache/histórico do navegador** sem antes exportar o CSV, porque limpar o cache apaga os registros salvos.
- **Nenhum dado sai do computador.** A ficha não envia nome nem telefone de tutor para servidor nenhum; tudo fica só naquele navegador.
- Se a tabela abrir vazia num dia que já tinha registro, confira se está no navegador certo e na data certa no calendário do topo.

### Perguntas rápidas

**Precisa de internet?** Para abrir pelo arquivo, não. Pelo link, só para carregar a página; depois de aberta, ela funciona e salva normalmente.

**Precisa pagar ou fazer cadastro?** Não. É gratuita e não pede login.

**Posso usar na minha clínica?** Pode. O projeto é de código aberto (licença MIT): use, copie e adapte livremente.

---

## 🛠️ Para programadores

- Um único arquivo `index.html`, com HTML, CSS e JavaScript puros — sem backend, sem build e sem dependências.
- Persistência em `localStorage`, com os registros separados por data e migração de chave legada.
- Exportação em CSV (separador `;`, compatível com Excel em português) e layout de impressão A4 paisagem.
- Publicável em qualquer hospedagem estática, como o GitHub Pages: basta servir o `index.html` na raiz.


## 📞 Contato

Sua clínica quer uma ferramenta sob medida, uma adaptação desta ficha ou outro serviço específico? Fale com a gente:

- **Mauricio Oliveira** — desenvolvimento e suporte técnico
  - WhatsApp: [(19) 99502-4993](https://wa.me/5519995024993)
  - E-mail: [mauricioakazi@outlook.com](mailto:mauricioakazi@outlook.com)
- **Lúcia Linhares** — anestesia veterinária
  - WhatsApp: [(88) 99676-7183](https://wa.me/5588996767183)

## Licença

MIT — uso livre, inclusive comercial, mantendo o aviso de copyright.
