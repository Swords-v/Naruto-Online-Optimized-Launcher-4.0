# Naruto Online Optimized Launcher 4.0

Launcher corrigido que une o melhor dos mods **Default Plus** e **Widescreen**, com renderização nativa do Flash preservada.

## Correções principais

- **Flash sempre renderiza em 1000×600** (resolução nativa do jogo)
- Escala visual via **CSS `transform: scale()`** — sem `el.width = viewport`
- **Ultrawide (21:9+):** letterbox 16:9 centralizado com barras pretas laterais
- **16:9 / 16:10:** preenchimento proporcional sem distorcer texto
- **Janela pequena:** scale down sem cortar
- **Quality MEDIUM** no modo GPU (Mode 1)
- **Quality LOW** no modo CPU (Mode 2 / SwiftShader)
- **wmode=direct** para melhor performance GPU

## Recursos incluídos

- Suporte a regiões: PT, EN, FR, DE, ES, PL
- Sistema de abas (botão **+**)
- Multi-contas otimizadas (aba em foco usa mais recursos)
- Autoclicker (**F8**)
- Limpeza de RAM
- Login salvo + botão Login
- Controle de volume por aba
- Fullscreen (**F11**)

## Modos de renderização

| Modo | Descrição |
|------|-----------|
| **Mode 1 — GPU Render** | ANGLE D3D11 + quality medium (recomendado) |
| **Mode 2 — CPU Render** | SwiftShader + quality low (fallback) |

Na primeira execução, escolha região e modo. Marque **Remember** para salvar em `region.txt` e `render_mode.txt`.

## Como usar

1. Execute `Optimized Launcher.exe`
2. Selecione região e modo de renderização
3. Teste **Mode 1** primeiro; se houver problemas, use **Mode 2**

## Estrutura

- `Optimized Launcher.exe` — launcher compilado (ULTRA)
- `Flash/` — Pepper Flash Player
- `src/` — código-fonte C# para rebuild
- `FlashLayoutScript.js` — script de layout (cópia de fallback; embutido no EXE)

## Rebuild

```powershell
cd "E:\Games\Naruto online\NARUTO ONLINE ULTRA\src"
dotnet build "Optimized Launcher.csproj" -c Release
cd ..
.\deploy.ps1
```

## Troubleshooting (tela preta / nao carrega)

Se o launcher abrir mas ficar preto sem carregar o site:

1. Execute **`deploy.ps1`** apos cada rebuild (copia as DLLs .NET necessarias).
2. Confirme que existem **nesta pasta**:
   - `Optimized Launcher.exe.config`
   - `System.Resources.Extensions.dll`
   - `System.Memory.dll`
   - `System.Buffers.dll`
   - `System.Runtime.CompilerServices.Unsafe.dll`
   - `System.Numerics.Vectors.dll`
3. Use **Mode 1 (GPU)** na primeira execucao.

**Nao apague** as DLLs `System.*` — o exe ULTRA recompilado depende delas para o CefSharp iniciar.


## Base técnica

- CefSharp 86 / Chromium 86
- Pepper Flash 29.0.0.171
- .NET Framework 4.7.2
