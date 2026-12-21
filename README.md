# Materiais de Estudo de Funções

Coleção de materiais didáticos teóricos e investigativos em **LaTeX/PDF** e apresentação matemática animada em **Python (Manim / Manim Slides)** exportada para **HTML**, desenvolvidos para a disciplina **Introdução ao Estudo das Funções** (Licenciatura em Matemática — Ifes).

O repositório reúne textos de apoio, resumos estruturados, listas de exercícios resolvidos e propostos e uma animação interativa sobre a inversão gráfica de funções, articulando diferentes registros de representação (algébrico, tabular, diagrama de setas e geométrico/cartesiano).

## Links de Acesso

- **Página do Projeto (GitHub Pages):** https://alexjordane.github.io/Materiais_Funcoes/
- **Apresentação Interativa — Função Inversa (HTML):** https://alexjordane.github.io/Materiais_Funcoes/inversa_slides.html
- **Materiais Didáticos (PDF):**
  - **Definição de Função:** [DefinicaoFuncao.pdf](./DefinicaoFuncao.pdf)
  - **Função Quadrática (Material Completo):** [Estudo_Quadratica.pdf](./Estudo_Quadratica.pdf)
  - **Resumo de Função Quadrática:** [Estudo_Quadratica_resumo.pdf](./Estudo_Quadratica_resumo.pdf)
  - **Função Exponencial:** [Estudo_Exponencial.pdf](./Estudo_Exponencial.pdf)
  - **Logaritmos e Função Logarítmica:** [Estudo_Logaritmo.pdf](./Estudo_Logaritmo.pdf)
- **Repositório no GitHub:** https://github.com/AlexJordane/Materiais_Funcoes/

---

## Conteúdo e Percurso Matemático

Os materiais estruturam um percurso contínuo pelo pensamento funcional, da formalização inicial do conceito de função às funções elementares e suas relações de inversão:

1. **Definição de Função e Sistemas Semióticos:** construção do conceito de função a partir do produto cartesiano $A \times B$ e de relações entre conjuntos, explorando cinco representações (lei de formação, pares ordenados, diagrama de setas, plano cartesiano e tabela).
2. **Função Quadrática:** articulação entre as formas algébricas (polinomial $ax^2 + bx + c$, canônica $a(x - x_v)^2 + y_v$, fatorada $a(x - x_1)(x - x_2)$ e soma-produto) e suas interpretações geométricas (vértice, raízes, concavidade, imagem, crescimento/decrescimento e estudo de sinais).
3. **Função Exponencial:** definição e condições de existência da base ($a > 0, a \neq 1$), propriedades de potenciação, comportamento assintótico, estudo de sinais, equações exponenciais (incluindo mudança de variável e bases variáveis $[f(x)]^{g(x)}$) e inequações exponenciais.
4. **Logaritmos e Função Logarítmica:** motivação a partir de uma situação-problema real de farmacocinética clínica (ajuste medicamentoso), propriedades operatórias, mudança de base, função logarítmica como inversa da exponencial, gráficos e equações exponenciais e logarítmicas.
5. **Função Inversa (Animação em Slides):** investigação visual da bijetividade e da simetria em relação à reta $y = x$ a partir da parábola $f(x) = x^2$ e sua inversa $f^{-1}(x) = \sqrt{x}$ após restrição de domínio e contradomínio para $\mathbb{R}^+$.

---

## Arquivos e Ferramentas do Repositório

### 1. Página Inicial (`index.html`)
Portal de entrada publicado no GitHub Pages que organiza o acesso direto aos cinco materiais em PDF, aos códigos-fonte em LaTeX e à apresentação interativa de Função Inversa em HTML.

### 2. Definição de Função (`DefinicaoFuncao.pdf` e `DefinicaoFuncao.tex`)
Roteiro introdutório (formato *article*) sobre a definição formal de função:
- Formalização lógica ($\forall\, x \in A,\; \exists!\, y \in B \mid (x, y) \in f$) e revisão de produto cartesiano $A \times B$.
- Análise de uma relação que **não** é função ($y = x + 1$ em $A = \{0,1,2,3\}$ e $B = \{-1,0,1,2,3\}$) representada nos cinco registros semióticos (com diagrama de setas e plano cartesiano em TikZ).
- Atividades propostas para análise das relações $y^2 = x^2$ e $y = (x-1)^2 - 1$.

### 3. Função Quadrática (`Estudo_Quadratica.pdf`, `Estudo_Quadratica.tex`, `Estudo_Quadratica_resumo.pdf` e `Estudo_Quadratica_resumo.tex`)
- **Material completo (`Estudo_Quadratica`):** apostila em 4 capítulos cobrindo representações algébricas (passagem da forma geral para a canônica por completamento de quadrados, demonstração das coordenadas do vértice $x_v = -\frac{b}{2a}$ e $y_v = -\frac{\Delta}{4a}$, dedução da fórmula das raízes, forma fatorada e relações de soma e produto inclusive para $\Delta < 0$), significado geométrico dos coeficientes e transformações gráficas, crescimento/decrescimento, estudo de sinais (6 casos em TikZ) e sistematização final.
- **Folha-resumo (`Estudo_Quadratica_resumo`):** síntese em página única reunindo as cinco caixas de destaque das representações algébricas e raízes para consulta rápida.

### 4. Função Exponencial (`Estudo_Exponencial.pdf` e `Estudo_Exponencial.tex`)
Apostila completa em 6 capítulos (com convenções de intervalos na notação de Bourbaki):
- **Capítulos 1 a 4:** fundamentos algébricos, condição de existência da base, propriedades de potenciação, forma geral parametrizada, gráficos para $a > 1$ e $0 < a < 1$, assíntota horizontal, domínio, imagem, monotonicidade, estudo de sinais e sistematização geral.
- **Capítulo 5:** equações exponenciais por redução a base comum, mudança de variável e **bases variáveis** ($[f(x)]^{g(x)} = 0$, $= 1$ e $= f(x)$), com exemplos comentados, exercícios propostos e resoluções passo a passo.
- **Capítulo 6:** inequações exponenciais, propriedades de monotonia, exemplos comentados, exercícios propostos e resoluções completas.

### 5. Logaritmos e Função Logarítmica (`Estudo_Logaritmo.pdf` e `Estudo_Logaritmo.tex`)
Apostila completa em 5 capítulos estruturada a partir de uma modelagem aplicada:
- **Capítulo 1:** situação-problema real em farmacocinética clínica (decaimento da concentração de um analgésico) e a limitação da redução a bases comuns.
- **Capítulo 2:** definição de logaritmo, consequências imediatas, sistemas decimal e natural, propriedades operatórias (produto, quociente e potência), desenvolvimento/redução de expressões, mudança de base, nota histórica e exercícios resolvidos e propostos.
- **Capítulo 3:** retorno e resolução do problema do ajuste medicamentoso.
- **Capítulo 4:** função logarítmica, determinação de domínio, gráficos ($a > 1$ e $0 < a < 1$), relação de inversão com a função exponencial e exercícios.
- **Capítulo 5:** equações exponenciais não redutíveis a bases comuns e equações logarítmicas (três tipos), com exemplos, exercícios resolvidos e propostos.

### 6. Apresentação Interativa: Invertendo uma Função (`inversa_slides.html` e `inversa_manim.py`)
Apresentação em slides autossuficiente gerada com **Manim** e **Manim Slides** (`FuncaoInversa(Slide)`), pronta para exibição direta no navegador (Reveal.js):
- Constrói $f(x) = x^2$ em $f: \mathbb{R} \to \mathbb{R}$, marca $(-2, 4)$ e $(2, 4)$ evidenciando a não-injetividade e inverte o gráfico para mostrar que a relação resultante não é função ($x = 4$ com duas imagens).
- Restringe domínio e contradomínio para $f: \mathbb{R}^+ \to \mathbb{R}^+$ (bijetora), foca no 1º quadrante e realiza a reflexão diagonal gerando $f^{-1}(x) = \sqrt{x}$.
- Sobrepõe $f(x) = x^2$ e $f^{-1}(x) = \sqrt{x}$ e traça o eixo de simetria $y = x$, destacando os pontos simétricos $(2, 4)$ e $(4, 2)$ em torno de $(3, 3)$.

**Controles de navegação na apresentação HTML:**
- `Seta para a Direita` (`→`): avança para o próximo slide (aguarde o ícone verde de *play* aparecer no canto inferior direito).
- `Seta para a Esquerda` (`←`): retorna ao slide anterior.
- `Barra de Espaço`: reinicia a animação do slide atual desde o começo.
- `F` / `ESC`: entra ou sai do modo de tela cheia.

**Como renderizar e gerar o HTML novamente:**
```bash
manim-slides render -- -qh inversa_manim.py FuncaoInversa
manim-slides convert FuncaoInversa inversa_slides.html --one-file
```

### Pré-requisitos para compilação local
- **Visualização imediata:** os PDFs e o arquivo `inversa_slides.html` podem ser abertos diretamente em qualquer leitor de PDF ou navegador web moderno.
- **Recompilação dos arquivos LaTeX (`.tex`):** requer uma distribuição LaTeX (como TeX Live ou MiKTeX) com os pacotes `tikz`, `pgfplots` e `tcolorbox`:
  ```bash
  pdflatex DefinicaoFuncao.tex
  pdflatex Estudo_Quadratica.tex
  pdflatex Estudo_Quadratica_resumo.tex
  pdflatex Estudo_Exponencial.tex
  pdflatex Estudo_Logaritmo.tex
  ```
- **Recompilação da animação em Manim Slides (`.py`):** requer Python, LaTeX, FFmpeg, Manim e Manim Slides:
  ```bash
  pip install manim manim-slides
  ```
- **Imagens institucionais:** os arquivos `.tex` e `inversa_manim.py` referenciam as imagens compartilhadas (`ifes.png`, `ifes.jpg`, `ifes.jpeg` e `CC.png`) na pasta irmã `../alexjordane.github.io/`.

---

## Autoria

Elaborado por **Alex Jordane**, em colaboração com Inteligência Artificial (Gemini).
