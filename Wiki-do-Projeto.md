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

| Elemento | Função | Widget |
|---|---|---|
| Título | Mostra o nome do filme | Text |
| Imagem | Mostra a imagem do filme | Image |
| Sinopse | Apresenta um resumo do filme | Text |
| Caixa de informações | Organiza a sinopse | Container |
| Botão Enredo | Acessa a página do enredo | Button |
| Botão Informações | Acessa a ficha técnica | Button |
| Botão Elenco | Acessa a página do elenco | Button |

A tela utiliza uma organização vertical dos elementos e caixas com bordas arredondadas para apresentar as informações.

## Tela de Elenco

| Elemento | Função | Widget |
|---|---|---|
| Botão voltar | Retorna para a tela anterior | IconButton |
| Indicador de página | Mostra a página atual | Text |
| Botão próximo | Avança para a próxima página | IconButton |
| Imagem do ator | Mostra a foto do ator | Image |
| Nome do ator | Identifica o ator | Text |
| Personagem | Mostra o personagem interpretado | Text |
| Caixa branca | Agrupa as informações | Container |
| Lista | Organiza os integrantes | ListView / Column |

---

# Funcionalidades e Implementação

## Tela Inicial

A tela inicial funciona como o menu principal do aplicativo. Ela permite que o usuário escolha qual informação deseja consultar.

Os três botões direcionam o usuário para as páginas correspondentes:

- **Enredo:** apresenta o enredo do filme.
- **Informações:** apresenta os dados técnicos.
- **Elenco:** apresenta os atores e seus personagens.

### Print

<img width="272" height="590" alt="telaInicial" src="https://github.com/user-attachments/assets/c0f22415-58ea-412d-b618-ea2c36223a34" />

---

## Tela de Enredo

A tela de enredo apresenta as informações relacionadas à história do filme.

As informações são organizadas em uma caixa branca, seguindo o padrão visual utilizado no aplicativo.

### Print

<img width="279" height="600" alt="enredo" src="https://github.com/user-attachments/assets/a7df4911-d633-41f7-a2aa-829c7ae5395e" />

---

## Tela de Informações ou ficha tecnica

A tela de informações apresenta os dados técnicos do filme, como ano, gênero, direção e outras informações relevantes.

### Print

<img width="281" height="606" alt="ficha" src="https://github.com/user-attachments/assets/b2329ae2-9412-4b87-b818-693a0a5994c5" />

---

## Tela de Elenco

A tela de elenco apresenta os principais atores do filme e seus respectivos personagens.

Os integrantes são organizados em uma lista, contendo uma imagem, o nome do ator e o personagem interpretado.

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
---


# Dados em JSON

As informações utilizadas pelo aplicativo são organizadas em arquivos JSON e carregadas para serem apresentadas nas telas.

Dessa forma, os dados do filme, elenco e outras informações podem ser organizados em listas e utilizados pelo aplicativo.

Exemplo:

vou colocar um print aqui

---


# Vídeo da Navegação

O vídeo deve apresentar a navegação completa pelo aplicativo, mostrando as telas e as funcionalidades disponíveis.

colocar videosc aqui lil bro

---


# Referências

As informações utilizadas no aplicativo foram obtidas a partir de fontes relacionadas ao filme, seus atores e sua produção.

https://cursinhodoxi.com.br/elenco-de-beetlejuice/

https://geekship.com.br/filmes/beetlejuice-relembre-a-historia-do-primeiro-filme-para-assistir-a-sequencia