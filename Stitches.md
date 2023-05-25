# O que é Stitches?
Stitches é uma biblioteca de CSS-in-Java, que quer dizer basicamente escrever os componentes do Css e propriedades na própria linguagem do Javascript.
Usamos Stitches para uma maior facilidade e manutenabilidade do código.
# Principais Funcionalidades do Stitches
* Variants:

Como mostrado na imagem a seguir, variantes permite variações de medida na mesma propriedade, as quais são reconhecidades pelo próprio javascript na atribuição da propriedade a um componente.

```javascript
const Button = styled('button', {
  // base styles

  variants: {
    color: {
      violet: {
        backgroundColor: 'blueviolet',
        color: 'white',
        '&:hover': {
          backgroundColor: 'darkviolet',
        },
      },
      gray: {
        backgroundColor: 'gainsboro',
        '&:hover': {
          backgroundColor: 'lightgray',
        },
      },
    },
  },
});

() => <Button color="violet">Button</Button>;
```
No caso ao escrever o "color=" são reconhecidas a violet e a gray com todas as propriedades já designadas.

* Custom Tokens:

Com essa funcionalidade podemos customizar objetos com valores de cores ou outros valores desejados, nos permitindo chamar ao longo do código o objeto correspondente ao valor desejado e não ter que memorizar qual valor está sendo atribuído por todo o projeto.

```javascript
const { styled } = createStitches({
  theme: {
    colors: {
      violet800: 'hsl(252 62% 54.9%)',
    },
  },
});
const Button = styled('button', {
  backgroundColor: '$violet800',
});

() => <Button>Button</Button>;
```

* Themes:

Stitches permite uma forma bem fácil de criar temas próprios.

```javascript
const { createTheme } = createStitches({...});

const darkTheme = createTheme({
  colors: {
    hiContrast: 'hsl(206,2%,93%)',
    loContrast: 'hsl(206,8%,8%)',

    gray100: 'hsl(206,8%,12%)',
    gray200: 'hsl(206,7%,14%)',
    gray300: 'hsl(206,7%,15%)',
    gray400: 'hsl(206,7%,24%)',
    gray500: 'hsl(206,7%,30%)',
    gray600: 'hsl(206,5%,53%)',
  },
  space: {},
  fonts: {},
});
```

E o tema pode ser passado para uso no documento pelo export:
```javascript
export const darkTheme = createTheme('dark-theme', {...});
```

* Utils:

Com o Utils podemos criar nossas próprias propriedades, combinação de propriedades...
```javascript
export const { styled, css } = createStitches({
  utils: {
    // Abbreviated margin properties
    m: (value) => ({
      margin: value,
    }),
    mt: (value) => ({
      marginTop: value,
    }),
    mr: (value) => ({
      marginRight: value,
    }),
    mb: (value) => ({
      marginBottom: value,
    }),
    ml: (value) => ({
      marginLeft: value,
    }),
    mx: (value) => ({
      marginLeft: value,
      marginRight: value,
    }),
    my: (value) => ({
      marginTop: value,
      marginBottom: value,
    }),

    // A property for applying width/height together
    size: (value) => ({
      width: value,
      height: value,
    }),

    // A property to apply linear gradient
    linearGradient: (value) => ({
      backgroundImage: `linear-gradient(${value})`,
    }),

    // An abbreviated property for border-radius
    br: (value) => ({
      borderRadius: value,
    }),
  },
});
```
# Considerações Finais
Além de todas essas funcionalidades o Stitches traz a vantagem de variáveis de escopo, o que quer dizer que os valores atribuídos aos componentes naquela parte do projeto, não afetarão todos os componentes do projeto, permitindo estilizar um botão em uma página sem se preocupar em afetar todos os demais botões das outras páginas.

# Como instalar?

![Instalação](https://github.com/xnd-dev/ipas/assets/71663097/6d80f04e-803e-4ed3-a1f5-d9cfc6b2e864)

# Importando

![importando](https://github.com/xnd-dev/ipas/assets/71663097/0b8d7a3f-a447-4431-9fcb-0913287ba744)

# Referências
* [Site oficial](https://stitches.dev/)
* [Documentação original](https://stitches.dev/docs/installation)
* [Documentação traduzida](https://stitches-docs-pt.vercel.app/docs/introduction)
* [Blog de alguns exemplos utilizado](https://www.javascript.christmas/2020/15)
