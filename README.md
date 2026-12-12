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
- Conectar nós arrastando o ⊕; linhas curvas, retas ou ortogonais; seta no fim, no início, nas duas pontas ou sem seta; pontas triângulo, aberta, círculo ou losango; traço contínuo, tracejado ou pontilhado, espessura e cor; curva ajustável arrastando a bolinha no meio da linha. “Editar todas as linhas” (menu Linhas) ou Shift+clique em várias linhas muda o estilo de uma vez; com todas selecionadas, as linhas novas seguem o mesmo estilo.
- Anexos em cada caixa: imagens (reduzidas automaticamente e mostradas dentro da caixa), exibidas como capa, miniaturas, grandes ou carrossel (botão “🖼 Exibir”), arquivos de até 5 MB e links. Arraste arquivos até a caixa ou cole uma imagem com Ctrl+V. Ficam no Firestore, em `users/{uid}/fluxolab_anexos/{id}` (miniatura e dados) e `.../partes/{n}` (o arquivo em pedaços de até ~700 KB), sem precisar do Storage (plano gratuito). Anexos que ficam sem caixa por mais de um dia são apagados ao entrar.
- Nó de ramificação: bolinha na saída de cada caixa (menos a primeira), de onde partem as linhas; clicar nela recolhe ou expande o ramo (mostra quantos itens estão escondidos). Liga e desliga em “Linhas”.
- Organização automática: mapa mental, horizontal ou vertical. Com “Organizar sozinho” ligado, o desenho se reorganiza a cada mudança, as caixas irmãs ficam centralizadas no mesmo nó e as linhas saem em chave; arrastar uma caixa entre as irmãs muda a ordem.
- Caixa selecionada: ⊕ ao lado cria tópico filho (Tab) e ⊕ embaixo cria tópico irmão (Enter).
- Arquivo de fluxogramas com pastas e busca; modelos prontos e “Salvar como modelo”.
- Desfazer/refazer, copiar/colar, zoom e exportação em PNG, SVG e JSON.

Os arquivos de backup (`*backup*.json`) ficam fora do Git pelo `.gitignore`.
