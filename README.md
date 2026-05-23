# Naruto Online Optimized Launcher 4

Launcher customizado para Naruto Online que combina o melhor das versões **3.0** e **2.0 Lite**, preservando a renderização original do Flash e modernizando o cliente para monitores atuais.

O projeto foi desenvolvido com foco em:

* estabilidade do Pepper Flash (PPAPI)
* compatibilidade com fullscreen e multi-conta
* widescreen funcional sem quebrar o input do jogo
* melhor gerenciamento de memória e renderização
* compatibilidade entre GPU e CPU rendering

---

# Sobre o projeto

O Launcher Optimized 4.0 foi criado a partir de engenharia reversa e estudo comparativo das versões anteriores do mod.

As versões:

* **3.0**
* **2.0 Lite**

foram utilizadas como baseline estrutural para entender:

* comportamento do PPAPI
* renderização do Flash
* lifecycle do Chromium/CEF
* comportamento do input do jogo
* sistema de widescreen
* fullscreen/minimize/resize

O objetivo principal foi unir:

* a estabilidade da versão 3.0
* com o sistema visual widescreen da 2.0 Lite

sem destruir o comportamento original do jogo.

---

# Arquitetura do widescreen

Diferente de abordagens modernas que alteram diretamente o tamanho físico do Flash, o Launcher 4.0 preserva a resolução nativa original do jogo.

## Como o sistema funciona

O Flash:

* continua renderizando internamente em **1000×600**
* mantém o backing store original do PPAPI
* preserva hitbox, mouse e coordenadas do jogo

O widescreen é aplicado visualmente via:

* CSS
* transformações de escala
* centralização proporcional
* letterboxing inteligente

Sem:

* alterar `embed.width`
* alterar `embed.height`
* stretch físico do plugin
* resize agressivo do Pepper Flash

---

# Correções principais

## Renderização nativa preservada

* Flash sempre renderiza em **1000×600**
* Sem resize físico do plugin
* Sem distorção de coordenadas do mouse
* Sem quebra de hit-testing

---

## Widescreen inteligente

### Ultrawide (21:9+)

* letterbox 16:9 centralizado
* barras laterais proporcionais
* sem stretch horizontal extremo

### Monitores 16:9 / 16:10

* preenchimento proporcional
* preservação da nitidez do texto
* sem blur agressivo

### Janelas pequenas

* scale down automático
* sem cortar interface
* sem overflow

---

## Correções de input do Flash

Grande parte do desenvolvimento da versão 4.0 foi focada em resolver:

* cliques mortos
* hit-testing quebrado
* problemas após minimizar/restaurar
* fullscreen quebrando o mouse
* resize destruindo o input

Foi descoberto que:

* o PPAPI do Pepper Flash depende do tamanho físico original do embed
* alterar o tamanho real do plugin quebra o mapeamento do mouse
* o Chromium continua enviando coordenadas diferentes do backing store do Flash

Por isso o projeto passou a seguir a mesma filosofia estrutural da versão 3.0:

* Flash físico fixo
* widescreen apenas visual
* lifecycle mínimo
* sem rebuild agressivo do embed

---

# Sistema de renderização

## Mode 1 — GPU Render

* ANGLE D3D11
* Flash Quality MEDIUM
* melhor performance
* recomendado para a maioria dos PCs

## Mode 2 — CPU Render

* SwiftShader
* Flash Quality LOW
* fallback para PCs incompatíveis com GPU acceleration

---

# Correção de tela branca

Alguns computadores apresentavam:

* launcher abrindo
* interface WinForms funcionando
* Chromium completamente branco

O problema foi rastreado até:

* inicialização do CEF
* renderização D3D11
* arquivos de configuração persistidos
* conflitos de GPU

A versão 4.0 implementa:

* fallback automático para CPU rendering
* bootstrap mais seguro do CEF
* melhor validação de arquivos necessários
* tratamento de erro no Chromium

---

# Recursos incluídos

## Sistema de abas

* botão "+"
* múltiplas contas simultâneas
* gerenciamento individual por aba

## Multi-conta otimizada

* aba em foco recebe prioridade de recursos
* melhor distribuição de CPU/RAM

## Autoclicker

* tecla F8

## Controle de volume

* volume individual por aba

## Login salvo

* botão Login
* persistência de credenciais

## Fullscreen

* tecla F11

## Limpeza de RAM

* gerenciamento automático de memória

## Suporte regional

* PT
* EN
* FR
* DE
* ES
* PL

---

# Estrutura do projeto

```text
Optimized Launcher.exe
Flash/
src/
locales/
swiftshader/
```

## Arquivos importantes

| Arquivo                  | Função                       |
| ------------------------ | ---------------------------- |
| `Optimized Launcher.exe` | Launcher principal           |
| `Flash/`                 | Pepper Flash Player          |
| `src/`                   | Código-fonte C#              |
| `FlashLayoutScript.js`   | Sistema de layout/widescreen |
| `deploy.ps1`             | Deploy local                 |
| `package-release.ps1`    | Empacotamento para release   |

---

# Como usar

## Primeira execução

1. Execute `Optimized Launcher.exe`
2. Escolha:

   * região
   * modo de renderização
3. Clique em **Remember** para salvar

Os dados serão armazenados em:

* `region.txt`
* `render_mode.txt`

---

# Modos de renderização

| Modo                    | Descrição                          |
| ----------------------- | ---------------------------------- |
| **Mode 1 — GPU Render** | ANGLE D3D11 + Flash Quality MEDIUM |
| **Mode 2 — CPU Render** | SwiftShader + Flash Quality LOW    |

---

# Rebuild do projeto

```powershell
cd "E:\Games\Naruto online\NARUTO ONLINE ULTRA\src"

dotnet build "Optimized Launcher.csproj" -c Release

cd ..

.\deploy.ps1
```

---

# Gerar release

```powershell
.\package-release.ps1
```

Importante:

* compacte a pasta inteira
* não envie apenas o `.exe`

---

# Troubleshooting

## Tela branca infinita

### Solução 1

Use:

* **Mode 2 (CPU)**

### Solução 2

Apague:

```text
render_mode.txt
```

### Solução 3

Crie um arquivo vazio:

```text
force_cpu_mode.flag
```

---

## Launcher não abre

Confirme que estes arquivos existem:

```text
Optimized Launcher.exe.config
System.Resources.Extensions.dll
System.Memory.dll
System.Buffers.dll
System.Runtime.CompilerServices.Unsafe.dll
System.Numerics.Vectors.dll
```

---

## Problemas após rebuild

Execute:

```powershell
.\deploy.ps1
```

---

# Base técnica

| Tecnologia     | Versão     |
| -------------- | ---------- |
| CefSharp       | 86         |
| Chromium       | 86         |
| Pepper Flash   | 29.0.0.171 |
| .NET Framework | 4.7.2      |

---

# Filosofia do projeto

O Launcher Optimized 4.0 não tenta substituir o comportamento original do Naruto Online.

A proposta do projeto é:

* preservar o pipeline original do Flash
* manter estabilidade do PPAPI
* modernizar a interface
* adicionar widescreen funcional
* melhorar performance
* melhorar multi-conta
* manter compatibilidade máxima

Toda a arquitetura do launcher foi construída respeitando os limites do Pepper Flash e do Chromium 86, evitando hacks agressivos que quebram:

* input
* renderização
* fullscreen
* minimize/restore
* troca de cenário

O resultado é um launcher mais moderno, estável e compatível com monitores atuais, sem perder o comportamento clássico do jogo.

Mod criado por SirSpringler
Melhorado por Swords
