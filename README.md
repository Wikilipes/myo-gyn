# Myo Gym

App de treino em casa para o kit de 40 kg (barra de 1,20 m, 2 halteres de 40 cm, anilhas de 5, 3 e 2 kg e corda). Cinco níveis, progressão automática a partir do esforço de cada série, sugestões de comida antes e depois do treino, agenda e painel de progresso. Funciona offline e instala no celular como um app.

## O que tem nesta pasta

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O app inteiro (código, fontes e dados do programa) |
| `manifest.webmanifest` | Nome, cores e ícones para instalar no celular |
| `sw.js` | Guarda uma cópia do app para funcionar sem internet |
| `icons/` | Ícones do app |
| `.nojekyll` | Diz ao GitHub Pages para servir os arquivos como estão |

## Publicar no GitHub Pages (sem usar terminal)

1. Entre em github.com e crie um repositório novo chamado `myo-gym`, público.
2. Na página do repositório vazio, clique em **uploading an existing file**.
3. Descompacte o .zip e arraste **todo o conteúdo da pasta** (os arquivos e a pasta `icons`) para a área de upload. Clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e clique em **Save**.
5. Espere 1 ou 2 minutos. O app fica em `https://wikilipes.github.io/myo-gym/` (troque `wikilipes` pelo seu usuário se for outro).

## Instalar no Android

1. Abra o endereço no Chrome do celular.
2. Toque no menu **⋮** e em **Instalar app** (em alguns aparelhos aparece como **Adicionar à tela inicial**).
3. O ícone da anilha aparece na tela inicial. Depois da primeira abertura, o app funciona sem internet.

## Atualizar o app

Substitua os arquivos no repositório pelos novos (arraste de novo em **Add file → Upload files**). Na próxima vez que você abrir o app, ele avisa **Nova versão disponível**; toque em **Atualizar**.

## Seus dados

- Ficam só no celular, no armazenamento do próprio app. Nada vai para o GitHub nem para nenhum servidor.
- Limpar os dados do site no Chrome ou desinstalar o app apaga o histórico. Exporte um backup de vez em quando em **Mais → Backup**. Para restaurar, use **Ajustes → Dados → Importar**.
- O repositório público contém só o código: nome, peso e treinos nunca entram nele.

## Ajustes que mudam o programa

- **Ajustes → Equipamento**: barra fixa de porta, super band, banco e mesa robusta trocam os exercícios automaticamente.
- **Mais → Anilhas**: inventário de anilhas e peso real das barras. Cadastrar anilhas de 1 kg deixa a progressão dos halteres bem mais fina.
- **Ajustes → Treino**: ritmo de progressão, descansos, HIIT de corda e janela de estudo.
- **Ajustes → Metas de nutrição**: calorias, proteína por kg e ritmo de ganho de peso.
