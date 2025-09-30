# Avaliando o Merge Semi-Estruturado: um estudo comparativo de corretude e desempenho da ferramenta SESAME

> **Status:** Pré-projeto de Trabalho de Conclusão de Curso concluído.

Este repositório contém o código-fonte (LaTeX) e os artefatos do pré-projeto de TCC do curso de Bacharelado em Engenharia de Software do IFPE - Campus Belo Jardim.

**Autor:** David Lucas Alves de Almeida (`dlaa@discente.ifpe.edu.br` | `david.almeida2707@gmail.com`)  
**Orientador:** Prof. Dr. Guilherme José de Carvalho Cavalcanti

---

## 📖 Sobre o Projeto

A integração de modificações concorrentes em projetos de software é uma tarefa crítica, suportada por ferramentas de merge. Contudo, a eficácia dessas ferramentas é limitada por um compromisso entre a simplicidade de abordagens textuais, que frequentemente geram conflitos espúrios, e a complexidade de abordagens estruturadas, que podem introduzir erros de compilação ou de comportamento de forma silenciosa.

Este trabalho tem como objetivo principal avaliar empiricamente a ferramenta de merge semi-estruturado SESAME, que utiliza separadores sintáticos específicos da linguagem para aprimorar a resolução de conflitos. Para isso, a ferramenta será integrada a um robusto framework de avaliação comparativa e executada em milhares de cenários de merge extraídos de projetos de código aberto. A eficácia de cada merge será verificada pela execução de suítes de teste automatizadas, classificando os resultados em corretos, incorretos ou com conflito, o que permite uma análise de desempenho e corretude frente a outras ferramentas do estado da arte.

**Palavras-chave:** Merge Semi-Estruturado, Ferramentas de Merge, Conflitos de Merge, Avaliação de Desempenho, Corretude de Software.

---

## 📁 Estrutura do Repositório

O projeto está organizado da seguinte forma:

-   `main.tex`: Arquivo LaTeX principal do documento.
-   `bibliografia.bib`: Base de dados das referências bibliográficas.
-   `ArtigoIFPE.sty`: Arquivo de estilo customizado para o template do IFPE.
-   `latexmkrc`: Arquivo de configuração para a compilação automatizada.
-   `/Imagens/`: Diretório contendo todas as imagens e figuras utilizadas no documento.
-   `/biblatex-abnt-34/`: Arquivos de estilo para a formatação da bibliografia no padrão ABNT.
-   `.gitignore`: Arquivo que especifica os arquivos e diretórios a serem ignorados pelo Git.

---

## ⚙️ Como Compilar o Documento

Para compilar o arquivo `.tex` e gerar o PDF, siga os passos abaixo.

### Pré-requisitos

1.  Uma distribuição LaTeX completa (ex: [MiKTeX](https://miktex.org/) para Windows ou [TeX Live](https://www.tug.org/texlive/) para Linux/macOS).
2.  [Visual Studio Code](https://code.visualstudio.com/) com a extensão [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) instalada.

### Passos para Compilação

1.  Clone este repositório:
    ```bash
    git clone https://github.com/davidalmd/pre-projeto-tcc-avaliacao-sesame
    ```
2.  Abra a pasta do projeto no Visual Studio Code.
3.  Abra o arquivo `main.tex`.
4.  Certifique-se de que a extensão LaTeX Workshop está configurada para compilar usando **`xelatex`**.
5.  Clique no ícone de "Play" (Build LaTeX project) no canto superior direito ou use o atalho `Ctrl+Alt+B`.

O arquivo `main.pdf` será gerado na raiz do projeto.