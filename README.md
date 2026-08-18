# foco()

## Acessibilidade Web — Navegação sem Mouse

O **foco()** é um projeto de acessibilidade web que demonstra como utilizar o teclado para navegar em uma página sem depender do mouse.

O projeto apresenta, de forma interativa, o funcionamento do **`.focus()`** e do **Focus Trap**, aplicados principalmente em um modal de confirmação.

## Objetivo

O objetivo é demonstrar como uma interface pode garantir uma navegação acessível para pessoas que possuem dificuldades ou limitações no uso de dispositivos apontadores.

O projeto trabalha com:

* Navegação pelo teclado;
* Controle de foco;
* Método `.focus()`;
* Focus Trap;
* Teclas `Tab` e `Shift + Tab`;
* Tecla `Esc` para sair do modal;
* Retorno do foco ao elemento que abriu o modal.

##  Público

O projeto aborda situações de pessoas com:

* Paralisia;
* Tremores essenciais;
* Amputações;
* LER;
* Baixa coordenação motora;
* Dificuldades de coordenação motora fina.

A proposta considera que, para algumas pessoas, o teclado pode ser o principal meio de navegação.

##  Problema

Quando um modal é aberto sem o controle correto do foco, o usuário pode continuar navegando pelos elementos que estão atrás da janela.

Isso pode fazer com que o foco fique invisível ou que o usuário não saiba onde está na página.

##  Solução

O projeto utiliza um **Focus Trap** para manter o foco dentro do modal.

O funcionamento é dividido em quatro etapas:

1. **Abrir** — o usuário acessa o botão utilizando `Tab` e pressiona `Enter` ou `Espaço`.
2. **Focar** — o JavaScript utiliza `.focus()` para colocar o foco dentro do modal.
3. **Prender** — `Tab` e `Shift + Tab` ficam limitados aos elementos do modal.
4. **Sair** — `Esc` fecha o modal e devolve o foco para o elemento anterior.

## Como testar

1. Pressione `Tab` até chegar ao botão **"Excluir conta"**.
2. Pressione `Enter`.
3. Pressione `Tab` várias vezes.
4. Observe que o foco permanece nos botões do modal.
5. Utilize `Shift + Tab` para voltar.
6. Pressione `Esc`.
7. O foco retorna para o botão original.

Todo o fluxo pode ser realizado sem utilizar o mouse.

## Tecnologias utilizadas

* HTML5
* CSS3
* JavaScript
* Google Fonts

O projeto utiliza as fontes **Fraunces**, **Manrope** e **JetBrains Mono**.

## 🔧 Principais funcionalidades

### Controle de foco

Ao abrir o modal, o projeto salva o elemento que estava com o foco:

```javascript
lastFocusedElement = document.activeElement;
```

Depois, o foco é direcionado para o primeiro elemento focável dentro do modal.

### Focus Trap

O código verifica a tecla `Tab` e impede que o foco escape do modal.

Se o usuário estiver no último elemento e pressionar `Tab`, o foco volta para o primeiro. Com `Shift + Tab`, ocorre o inverso.

### Escape

A tecla `Esc` fecha o modal e devolve o foco ao elemento que o abriu.

## ⌨️ Teclas

| Tecla         | Função                      |
| ------------- | --------------------------- |
| `Tab`         | Avança entre os elementos   |
| `Shift + Tab` | Volta entre os elementos    |
| `Enter`       | Ativa o botão selecionado   |
| `Espaço`      | Ativa elementos interativos |
| `Esc`         | Fecha o modal               |

## Estrutura

```text
foco/
│
├── index.html
└── README.md
```

O `index.html` contém a estrutura HTML, os estilos CSS e o código JavaScript do projeto.

## Como executar

Não é necessário instalar nenhuma dependência.

Basta abrir o arquivo:

```text
index.html
```

em um navegador.

Também é possível utilizar o **Live Server** no Visual Studio Code.

## Recursos de acessibilidade

O projeto utiliza:

* `role="dialog"`;
* `aria-modal="true"`;
* `aria-labelledby`;
* `aria-describedby`;
* Indicador visual de foco;
* Navegação pelo teclado;
* Controle de foco com JavaScript;
* Suporte a `prefers-reduced-motion`.

## Seções do projeto

A página está organizada em:

1. **Problema**
2. **Solução**
3. **Demonstração ao vivo**
4. **Requisitos técnicos**
5. **Implementação**

A seção de implementação apresenta o código responsável pelo controle de foco e pelo Focus Trap.

##  Melhorias futuras

Possíveis melhorias:

* Separar HTML, CSS e JavaScript em arquivos individuais;
* Adicionar testes automatizados de acessibilidade;
* Criar outros exemplos de componentes acessíveis;
* Testar com leitores de tela;
* Utilizar ferramentas como Lighthouse e axe DevTools;
* Publicar o projeto no GitHub Pages.

## Projeto

**Nome:** foco()

**Tema:** Acessibilidade Web — Perfil Motor

**Conceitos principais:** `.focus()` e Focus Trap

**Ano:** 2026

## Licença

Projeto desenvolvido para fins educacionais e acadêmicos.
