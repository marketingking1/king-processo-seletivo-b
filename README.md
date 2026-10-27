# Processo seletivo de professores: versão B (teste A/B)

Cópia do formulário de `site.kingoflanguages.com.br/professores/` (versão A) para o teste A/B.
Esta versão fica em **`site.kingoflanguages.com.br/professores-b/`** e pode ser editada à vontade:
a versão A mora em outro repositório (`king-processo-seletivo`) e não muda quando você mexe aqui.

## Como editar

Tudo fica em um único arquivo, o `index.html` (HTML, CSS e JS, sem build).
Textos, perguntas e opções podem ser trocados direto nele.

Cada `push` na `main` publica sozinho em cerca de 1 minuto (GitHub Actions → Deploy Hook da Vercel).
Antes de editar, faça `git pull` para partir da versão mais nova.

## Não mexer sem falar com o marketing

- O envio para o backend (`rh-lp-session`) e os nomes dos campos enviados.
- O Pixel do Meta (`748767274685022`) e os eventos `Lead` e `Contact`.
- A geração do `session_id`, a captura de UTMs, `fbclid`, `fbc` e `fbp`.

O teste separa A e B pela URL da página (`/professores/` × `/professores-b/`),
então não é preciso marcar nada no formulário.
