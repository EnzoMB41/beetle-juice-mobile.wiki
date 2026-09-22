# Wiki do Projeto

## Dados do Filme

### Os Fantasmas se Divertem

**Título original:** Beetlejuice  
**Título em português:** Os Fantasmas se Divertem  
**Ano:** 1988  
**Direção:** Tim Burton  
**Gênero:** Comédia, fantasia e terror

### Sinopse

Após morrerem em um acidente, Adam e Barbara Maitland descobrem que continuam presos à sua antiga casa. Quando uma nova família se muda para o local, eles tentam assustá-la para recuperar sua casa. Para isso, acabam recorrendo ao excêntrico fantasma Beetlejuice.

---

# Descrição dos Elementos

## Tela Inicial

A tela inicial funciona como a página principal do aplicativo. Nela são
apresentados os principais dados do filme e os botões que permitem acessar
as outras telas.

| Elemento | Função | Widget | Classe, variável ou método associado |
|---|---|---|---|
| Título e ano | Mostra o nome e o ano do filme | `Text` | `filme.titulo` e `filme.ano` |
| Ícone de configurações | Apresenta o botão de configurações | `IconButton` | `Icons.settings` |
| Imagem do filme | Mostra o pôster do filme | `Image.asset` | `filme.poster` |
| Sinopse | Apresenta o resumo do filme | `Text` | `filme.sinopse` |
| Caixa da sinopse | Organiza e destaca a sinopse | `Container` | `BoxDecoration` |
| Botão Enredo | Acessa a tela de enredo | `ElevatedButton` | `Navigator.push()` → `Enredo()` |
| Botão Informações | Acessa a ficha técnica | `ElevatedButton` | `Navigator.push()` → `Informacoes()` |
| Botão Elenco | Acessa a tela de elenco | `ElevatedButton` | `Navigator.push()` → `Elenco()` |
| Organização dos elementos | Organiza os elementos verticalmente | `Column` | `children` |
| Organização dos botões | Organiza os botões horizontalmente | `Row` | `children` |
| Espaçamentos | Cria espaços entre os elementos | `SizedBox` | `height` |
| Rolagem da tela | Permite rolar o conteúdo | `SingleChildScrollView` | `child` |
| Fundo | Cria o fundo em degradê | `Container` | `LinearGradient` |

Os dados apresentados na tela inicial são carregados através do método
`FilmeService.carregarFilme()` e armazenados na variável `filme`.

Os atributos `filme.titulo`, `filme.ano`, `filme.poster` e `filme.sinopse`
são utilizados para apresentar as informações do filme.

---

## Tela de Enredo

A tela de enredo apresenta as informações relacionadas à história do filme.

As informações são organizadas em uma caixa branca, seguindo o padrão visual
utilizado no aplicativo.

Os principais elementos utilizados são `Text`, `Container` e os componentes
de organização da tela.

---

## Tela de Informações

A tela de informações apresenta os dados técnicos do filme, como ano, gênero,
direção e outras informações relevantes.

As informações são organizadas em caixas para facilitar a leitura e manter o
padrão visual do aplicativo.

---

## Tela de Elenco

A tela de elenco apresenta os principais atores do filme e seus respectivos
personagens.

Os integrantes são organizados em uma lista, contendo uma imagem, o nome do
ator e o personagem interpretado.

| Elemento | Função | Widget |
|---|---|---|
| Botão voltar | Retorna para a tela anterior | `IconButton` |
| Indicador de página | Mostra a página atual | `Text` |
| Botão próximo | Avança para a próxima página | `IconButton` |
| Imagem do ator | Mostra a foto do ator | `Image` |
| Nome do ator | Identifica o ator | `Text` |
| Personagem | Mostra o personagem interpretado | `Text` |
| Caixa de informações | Agrupa as informações | `Container` |
| Lista de integrantes | Organiza os integrantes | `ListView` / `Column` |

---

# Funcionalidades e Implementação

## Tela Inicial

A tela inicial funciona como o menu principal do aplicativo. Ela permite que
o usuário escolha qual informação deseja consultar.

Os três botões direcionam o usuário para as páginas correspondentes:

- **Enredo:** apresenta o enredo do filme.
- **Informações:** apresenta os dados técnicos.
- **Elenco:** apresenta os atores e seus personagens.

A navegação é realizada através do método `Navigator.push()`, que abre a tela
selecionada.

### Print

<img width="272" height="590" alt="telaInicial" src="https://github.com/user-attachments/assets/c0f22415-58ea-412d-b618-ea2c36223a34" />

---

## Tela de Enredo

A tela de enredo apresenta as informações relacionadas à história do filme.

As informações são organizadas em uma caixa branca, seguindo o padrão visual
utilizado no aplicativo.

### Print

<img width="279" height="600" alt="enredo" src="https://github.com/user-attachments/assets/a7df4911-d633-41f7-a2aa-829c7ae5395e" />

---

## Tela de Informações

A tela de informações apresenta os dados técnicos do filme, como ano, gênero,
direção e outras informações relevantes.

### Print

<img width="281" height="606" alt="ficha" src="https://github.com/user-attachments/assets/b2329ae2-9412-4b87-b818-693a0a5994c5" />

---

## Tela de Elenco

A tela de elenco apresenta os principais atores do filme e seus respectivos
personagens.

Os integrantes são organizados em uma lista, contendo uma imagem, o nome do
ator e o personagem interpretado.

### Print

<img width="278" height="606" alt="elenco" src="https://github.com/user-attachments/assets/d029c9fe-9dff-47b2-9e9f-6cfa2802eb3a" />

---

# Navegação

O aplicativo possui navegação entre diferentes telas.

A partir da tela inicial, o usuário pode acessar:

```text
Tela Inicial
   ├── Enredo
   ├── Informações
   └── Elenco
```


# Dados em JSON

As informações utilizadas pelo aplicativo são organizadas em arquivos JSON e carregadas para serem apresentadas nas telas.

Dessa forma, os dados do filme, elenco e outras informações podem ser organizados em listas e utilizados pelo aplicativo.

Exemplo:

<img width="975" height="843" alt="image" src="https://github.com/user-attachments/assets/8de71c41-eb2a-43dd-b310-e8bba758f3c7" />

---


# Vídeo da Navegação

O vídeo vai apresentar a navegação completa do aplicativo.


https://github.com/user-attachments/assets/a424b265-1737-4577-a917-d382ecd95f88



---


# Referências

As informações utilizadas no aplicativo foram obtidas a partir de fontes relacionadas ao filme, seus atores e sua produção.

https://cursinhodoxi.com.br/elenco-de-beetlejuice/

https://geekship.com.br/filmes/beetlejuice-relembre-a-historia-do-primeiro-filme-para-assistir-a-sequencia