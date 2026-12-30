# 📖 PDF Reader

*[English version](README.en.md)*

Leitor de PDF para leitura guiada: um marcador anda palavra por palavra e o **modo foco** escurece o resto do texto,
deixando só a linha atual acesa. Também lê em voz alta, com vozes neurais que rodam no seu próprio PC, sem internet.
Windows. **Gratuito e de código aberto** (GPL-3.0). Este repositório só tem os downloads: o código-fonte fica em
[ggekkos/pdf_reader](https://github.com/ggekkos/pdf_reader).

**⬇️ [Baixar a versão mais nova](https://github.com/ggekkos/pdf-reader-releases/releases/latest)**: `PDFReader.exe`.
Não precisa instalar nem ter Python: é só baixar e abrir. Confira o arquivo com o `SHA256SUMS.txt` (veja abaixo).

## Como usar
1. Baixe o `PDFReader.exe` na página de [Releases](https://github.com/ggekkos/pdf-reader-releases/releases/latest)
   e abra. Se quiser, mova para uma pasta fixa e crie um atalho.
2. Na tela inicial, clique para abrir um PDF ou arraste o arquivo para a janela. As leituras recentes e o
   "continue reading" ficam ali.
3. **Espaço** começa/pausa a leitura. O botão **Aa** muda tema (escuro, claro, sépia, preto), fonte, tamanho,
   espaçamento, largura da coluna, velocidade e voz.

Recursos:
- Marcador de palavra e modo foco, cada um pode ser ligado ou desligado.
- **PDF** (ou a tecla P): mostra a página original do PDF ao lado, com a palavra atual marcada, para conferir erros de
  extração. **Ctrl + roda do mouse** dá zoom.
- Pula cabeçalhos, rodapés e números de página repetidos (dá para desligar em **Aa**). Palavras quebradas com hífen
  na virada da página são juntadas.
- Sumário do PDF (**☰** ou S) e busca que ignora acentos e maiúsculas (**Ctrl+F**).
- Tempo estimado até o fim do capítulo, na velocidade escolhida.
- O progresso é guardado pelo conteúdo do PDF: mover ou renomear o arquivo não perde nada.
- **Ler em voz alta** (**🔊 Listen** ou a tecla V): a frase falada fica destacada e as páginas viram sozinhas.

## Vozes
Há vozes em português do Brasil, inglês americano e inglês britânico (motores [Piper](https://github.com/OHF-Voice/piper1-gpl)
e [Kokoro](https://github.com/thewh1teagle/kokoro-onnx)). Escolha uma no mesmo idioma do PDF. As vozes não vêm junto
com o app: na primeira vez que você usa uma, o app pergunta e baixa (63 a 116 MB) para `%APPDATA%\PDFReader\voices`.
Depois disso funciona sem internet. A lista completa, com as licenças de cada voz, está no
[README do código-fonte](https://github.com/ggekkos/pdf_reader#voices). Algumas (Dii, Miro) são só para uso pessoal,
não comercial.

## Atalhos

| Tecla | Ação |
|---|---|
| Espaço | ler / pausar (ou parar a voz) |
| V | ler em voz alta / parar |
| ↑ ↓ | linha anterior / próxima |
| ← → | palavra anterior / próxima |
| PgUp PgDn | página anterior / próxima |
| P | mostrar / esconder o PDF original |
| Ctrl + roda, Ctrl+= / Ctrl+- / Ctrl+0 | zoom no PDF original |
| S | sumário |
| Ctrl+F, F3 / Shift+F3 | buscar, próximo / anterior |
| Ctrl+O | abrir PDF |
| Esc | voltar para a tela inicial |
| Clique | pular para a palavra |

## Windows: aviso do SmartScreen
O `.exe` não tem assinatura digital, então o Windows pode mostrar o aviso do SmartScreen ("O Windows protegeu o
computador"). Confira o arquivo com o `SHA256SUMS.txt` e clique em **Mais informações → Executar assim mesmo**.

**Conferir o download:** no PowerShell, na pasta do download, rode `Get-FileHash .\PDFReader.exe` e compare com a
linha do `SHA256SUMS.txt`. Baixe só da página oficial de
[Releases](https://github.com/ggekkos/pdf-reader-releases/releases/latest): outra cópia pode ter sido alterada.

Cada `.exe` é compilado pelo GitHub Actions deste repositório, direto do código-fonte público; as notas de cada
versão dizem de qual commit ele veio.

## Onde ficam os dados
Preferências e progresso em `%APPDATA%\PDFReader\data.json`, vozes em `%APPDATA%\PDFReader\voices`. Para remover
tudo, apague o `PDFReader.exe` e essa pasta.

## Problemas e sugestões
Abra uma [issue](https://github.com/ggekkos/pdf-reader-releases/issues).

## Licença
Software livre sob a [GPL-3.0](LICENSE) (ou posterior), fornecido "como está", sem garantia. O código-fonte
completo está em [ggekkos/pdf_reader](https://github.com/ggekkos/pdf_reader).
