<p>
  <img src="docs/readme/capa.png" width="100%" alt="O site do Finan+, para Android, web e Linux.">
</p>

**Ver o site:** [finanplus-web.github.io](https://finanplus-web.github.io/)<br>
**Baixar o app:** [Android](https://github.com/finanplus-web/finan_plus_android) · [Web](https://finanplus-web.github.io/finan_plus/) · [Linux](https://github.com/finanplus-web/finan_plus_linux/releases/latest)

Esta é a página que apresenta o Finan+, um app gratuito e aberto para cuidar do seu dinheiro. O código do app fica nos repositórios de cada versão; aqui está só o site.

## Estrutura

```
index.html          página principal
404.html            página de erro (volta para o início)
favicon.ico         ícone da aba
assets/site.css     cores, letras e layout
assets/             ícones, foto, imagem de prévia (og-finan-plus.png)
assets/fonte/       fonte Bricolage Grotesque e a licença dela (OFL)
assets/telas/       capturas de tela do Android e da web
assets/icones-LICENCA.txt  licença MIT dos ícones Phosphor, que ficam dentro do index.html
docs/readme/        imagens deste README
.nojekyll           faz o GitHub Pages servir os arquivos sem processamento
```

## Atualizar

Edite os arquivos, faça commit e push na branch `main`. O GitHub Pages republica sozinho.

O site segue o visual do app, o [Saldo gigante](https://github.com/finanplus-web/finan_plus_android/blob/main/docs/design/SALDO-GIGANTE.md). As capturas do Android vêm da ramificação [`fotos-de-teste`](https://github.com/finanplus-web/finan_plus_android/tree/fotos-de-teste), em WebP com 640 px de largura.

## Publicar do zero

1. Na conta **finanplus-web**, crie um repositório público chamado exatamente `finanplus-web.github.io`.
2. Envie todo o conteúdo desta pasta para a raiz do repositório (incluindo o arquivo oculto `.nojekyll`).
3. Em **Settings › Pages**, em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Aguarde 1 a 2 minutos e abra https://finanplus-web.github.io/

A versão web do app continua em https://finanplus-web.github.io/finan_plus/.

## Feito com IA

Uso IA para escrever o código deste site. Eu decido o que ele mostra, confiro e escolho o que entra. O código está aberto para quem quiser conferir.

## Licença

Copyright (C) 2026 Juscelino Be, sob a GPL-3.0.

<p>
  <a href="https://github.com/bezkyn"><img src="docs/readme/bezkyn.svg" width="22" align="top" alt=""></a> Feito por <a href="https://github.com/bezkyn"><b>bezkyn</b></a>
</p>
