# FluxoLab

Editor de fluxogramas e mapas mentais de projetos, em um único arquivo HTML (sem instalação, sem servidor).

## Como usar

- Abra o `index.html` no navegador (duplo clique), ou rode `powershell -ExecutionPolicy Bypass -File serve.ps1` e acesse http://localhost:8095.
- Tudo é salvo automaticamente no navegador (localStorage). Use **Exportar** na barra lateral para fazer backup em `.json`.

## Recursos

- Edição no estilo MindMeister: `Tab` cria subtópico, `Enter` cria irmão, digitar substitui o texto, duplo clique edita.
- Formas de fluxograma (processo, início/fim, decisão, elipse, dados, nota), cores, negrito e texto nas linhas.
- Conectar nós arrastando o ⊕; linhas curvas, retas ou ortogonais, com ou sem setas.
- Organização automática: mapa mental, horizontal ou vertical.
- Arquivo de fluxogramas com pastas e busca; modelos prontos e “Salvar como modelo”.
- Desfazer/refazer, copiar/colar, zoom e exportação em PNG, SVG e JSON.

Os arquivos de backup (`*backup*.json`) ficam fora do Git pelo `.gitignore`.
