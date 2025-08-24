## 📌 Descrição
Este projeto analisa os **500 filmes mais relevantes** com base em dados de bilheteria mundial.

**O que faz:**  
- Limpa e pré-processa os dados para análise confiável  
- Calcula correlações entre variáveis numéricas, como custo de produção e arrecadação  
- Identifica e visualiza os filmes com maior custo de produção e arrecadação  
- Compara arrecadação mundial e doméstica, mostrando o impacto de cada mercado  
- Calcula percentuais de participação dos filmes mais lucrativos  
- Analisa a evolução da bilheteria mundial nos últimos 25 anos  
- Compara arrecadação por gênero (Ação, Aventura e outros)  
- Gera gráficos e visualizações para melhor interpretação dos dados  

**Por que foi feito:**  
- Para entender padrões de sucesso e investimento no cinema  
- Para fornecer insights sobre quais filmes e gêneros têm maior retorno financeiro  
- Para permitir análises comparativas entre arrecadação mundial e doméstica  

**Com o que foi construído:**  
- Linguagem de programação **Python**  
- Bibliotecas **Pandas** e **NumPy** para manipulação e análise de dados  
- Biblioteca **Matplotlib** para visualização de gráficos  

---

## ⚙️ Pré-requisitos
Antes de executar o projeto, você precisa ter instalado:

- [Python 3.8+](https://www.python.org/downloads/)
- [pip](https://pip.pypa.io/en/stable/)  

---

## 📥 Instalação
Clone este repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
````

Crie um ambiente virtual (opcional, mas recomendado):

```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

> Caso não tenha `requirements.txt`, instale manualmente:

```bash
pip install pandas numpy matplotlib
```

---

## ▶️ Uso

1. Coloque o arquivo **`top-500-movies.csv`** na pasta do projeto.
2. Execute o script principal:

```bash
python analise_filmes.py
```

O script irá:

* Mostrar estatísticas e médias de arrecadação
* Exibir gráficos de correlação, distribuição de bilheteria e evolução temporal
* Comparar arrecadações entre gêneros e filmes

---

## 📊 Exemplos de saída

* **Matriz de correlação** entre custo de produção, bilheteria mundial e doméstica
* **Gráficos de barras** dos filmes mais caros e mais lucrativos
* **Gráfico de linha** mostrando evolução da arrecadação nos últimos 25 anos
* **Gráfico de pizza** com percentual de participação do Top 20
* **Comparação por gênero** mostrando arrecadação de filmes de Ação e Aventura

---

## 📚 Tecnologias

* **Pandas** → manipulação e limpeza de dados
* **NumPy** → operações matemáticas
* **Matplotlib** → gráficos e visualizações

---

## 🙌 Contribuição

Contribuições são bem-vindas!

1. Faça um fork do projeto
2. Crie uma branch (`git checkout -b feature/minha-feature`)
3. Commit suas mudanças (`git commit -m 'Adicionei minha feature'`)
4. Push para a branch (`git push origin feature/minha-feature`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está sob a licença **MIT** – veja o arquivo [LICENSE](LICENSE) para mais detalhes.

```

---

Se você quiser, posso também criar **um `requirements.txt` pronto** para este projeto, com as versões recomendadas das bibliotecas. Isso deixa tudo mais fácil de instalar. Quer que eu faça?
```
