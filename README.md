# 🏃‍♂️ Catálogo de Produtos — Loja de Artigos Esportivos

Projeto desenvolvido como atividade prática da Unidade Curricular de **Linguagem de Marcação**. O objetivo principal é aplicar a estruturação semântica e visual de dados complexos em HTML5 e CSS3, utilizando diferentes tipos de listas e tabelas avançadas.

---

## 🎯 Objetivos do Projeto

* **Organização Hierárquica:** Estruturar categorias, subcategorias e especificações de artigos esportivos utilizando listas não ordenadas, ordenadas, de definição e aninhadas.
* **Estruturação Tabular:** Apresentar fichas técnicas, preços, disponibilidade e comparativos de produtos através de tabelas semânticas (`<thead>`, `<tbody>`, `<tfoot>`).
* **Formatação e Layout:** Aplicar atributos de dimensionamento, alinhamento, espaçamento e mesclagem de células (`colspan` e `rowspan`), além de estilização visual com CSS para garantir legibilidade e acessibilidade.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica do conteúdo, listas e tabelas.
* **CSS3:** Estilização visual, paleta de cores, bordas, espaçamentos e controle de contraste.

---

## 📋 Recursos Implementados

### 1. Listas (`<ul>`, `<ol>`, `<dl>`)
* **Listas Não Ordenadas (`<ul>`):** Utilizadas para agrupar as principais modalidades e departamentos da loja (ex.: *Corrida, Musculação, Esportes Coletivos*).
* **Listas Ordenadas (`<ol>`):** Aplicadas para destacar rankings de produtos mais vendidos e passos de recomendação de uso/manutenção.
* **Listas de Definição (`<dl>`, `<dt>`, `<dd>`):** Empregadas como um glossário técnico para explicar tecnologias dos materiais (ex.: *Tecido Dry-Fit, Amortecimento em Gel, Solado Antiderrapante*).
* **Listas Aninhadas:** Combinação de listas para criar subcategorias detalhadas dentro de cada departamento.

### 2. Tabelas (`<table>`)
* **Estrutura Semântica:** Separação clara entre cabeçalho (`<thead>`), corpo de dados (`<tbody>`) e rodapé de resumo/totais (`<tfoot>`).
* **Mesclagem de Células:** Uso de `colspan` para títulos de categorias internas e `rowspan` para agrupar variações de um mesmo modelo ou marca.
* **Alinhamento e Espaçamento:** Configuração de preenchimento interno, espaçamento entre células, larguras proporcionais e alinhamento vertical/horizontal para facilitar a leitura dos valores e descrições.
* **Estilização Visual:** Aplicação de cores alternadas nas linhas (efeito *zebra*), destaque nos cabeçalhos, bordas definidas e fundos personalizados para melhorar a experiência visual.

---

## 📂 Estrutura de Arquivos

```text
📁 catalogo-artigos-esportivos/
 ├── 📄 index.html      # Página principal com o catálogo, listas e tabelas documentadas
 ├── 📄 style.css       # Folha de estilos responsável pela identidade visual e formatação
 └── 📄 README.md       # Documentação do projeto
