# FluxoLab

Editor de fluxogramas e mapas mentais de projetos, em um único arquivo HTML (sem instalação, sem servidor).

## Como usar

- Publicado pelo GitHub Pages; para testar localmente rode `powershell -ExecutionPolicy Bypass -File serve.ps1` e acesse http://localhost:8095.
- Login por e-mail e senha (Firebase Authentication), no projeto Firebase próprio `fluxolab-fb62f` (plano gratuito Spark), separado da Agenda FIT. Firestore em `southamerica-east1` (São Paulo).
- Os fluxogramas ficam no Firestore, em `users/{uid}/fluxolab/{id}`, e os modelos em `users/{uid}/fluxolab_modelos/{id}`. Só o dono da conta lê e grava (regra `users/{uid}/**`). Nada fica guardado só no navegador.
- Na primeira entrada, fluxogramas da versão antiga (salvos só no navegador) são oferecidos para envio à nuvem.
- **Exportar** na barra lateral gera uma cópia extra em `.json` (não envie esses arquivos ao GitHub).

## Recursos

- Edição no estilo MindMeister: `Tab` cria subtópico, `Enter` cria irmão, digitar substitui o texto, duplo clique edita.
- Formas de fluxograma (processo, início/fim, decisão, elipse, dados, nota) e a forma “só texto”, sem caixa.
- Formatação por palavra: negrito, itálico, sublinhado, tamanho e cor de cada trecho (barrinha que aparece ao editar).
- Tamanho de cada caixa: automático (acompanha o texto) ou fixo, arrastando o canto.
- Conectar nós arrastando o ⊕; linhas curvas, retas ou ortogonais; seta no fim, no início, nas duas pontas ou sem seta; pontas triângulo, aberta, círculo ou losango; traço contínuo, tracejado ou pontilhado, espessura e cor; curva ajustável arrastando a bolinha no meio da linha.
- Organização automática: mapa mental, horizontal ou vertical.
- Arquivo de fluxogramas com pastas e busca; modelos prontos e “Salvar como modelo”.
- Desfazer/refazer, copiar/colar, zoom e exportação em PNG, SVG e JSON.

Os arquivos de backup (`*backup*.json`) ficam fora do Git pelo `.gitignore`.
