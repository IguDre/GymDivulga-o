# GymDivulga-o

Página de divulgação do **focusGym**: um iPhone na tela com o app instalado.

- Toque no ícone do focusGym (em destaque) e o app abre dentro do iPhone, com um vídeo mostrando o uso real: plano da semana (força e corrida), Hyrox, assistente, dieta, estatísticas e treino guiado com timer.
- Quando o vídeo acaba, o app de verdade (focusgym.pages.dev) abre direto.
- Só três apps na tela: focusGym (centro), Telefone e WhatsApp (dock).
- Botão Compartilhar: abre o menu do aparelho ou, onde ele não existe, WhatsApp e copiar link.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | A página (abre direto no navegador) |
| `compartilhar.jpg` | Imagem que aparece na prévia do link |
| `focusgym-demo-tela.mp4` | Vídeo que roda dentro do iPhone |
| `focusgym-apresentacao.mp4` | Vídeo de apresentação com legendas, para postar |

Os contatos ficam no objeto `CONTACTS`, no começo do script do `index.html`.

Para publicar: Settings → Pages → Deploy from branch → `main` / root.
