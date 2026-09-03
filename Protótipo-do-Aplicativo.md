# Protótipo:

## Menu Home (Primeira Tela)
### Esta é a primeira tela de exibição do aplicativo onde será apresentado a sinopse junto a capa, além de quatro botões interativos
- Configurações (representado pela engrenagem)
- Enredo
- Elenco
- Informações
<img width="351" height="440" alt="image" src="https://github.com/user-attachments/assets/ec8fc073-fe90-45a2-8a5b-203df3bcc919" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Barra superior | AppBar | title |
| Título | Text | Filme.titulo |
| Capa | Image.asset | Filme.imagem |
| Sinopse | Text | Filme.sinopse |
| Botões | ElevatedButton | Navegacao.rotulo |
| Configurações | IconButton | Icons.settings |
| Fundo | Container | BoxDecoration |

---

## exemplo do Json da página home


```json
{
  "filme": {
    "tituloOriginal": "Beetlejuice",
    "tituloBrasil": "Os Fantasmas se Divertem",
    "ano": "1988",
    "poster": "poster_beetlejuice.jpg",
    "sinopse": "Após morrerem em um acidente, Barbara e Adam se tornam fantasmas presos em sua casa. Quando uma família excêntrica se muda, eles contratam Beetlejuice, um espírito caótico, para expulsá-los. Lydia, que vê fantasmas, acaba complicando tudo."
  }
}
```

---

## Aba Elenco (Segunda Tela)
### Nesta Tela, o Usuário terá acesso ao elenco principal do filme.
### Para alternar entre as paginas com os Atores foram adicionados os botões "Anterior" e "Posterior" representados pelos símbolos de "<" & ">".
### Também foi adicionado um botão "Retornar" em forma de *Seta para a esquerda* que por sua vez, te leva de volta para o *Menu Home*

<img width="352" height="439" alt="image" src="https://github.com/user-attachments/assets/78686a38-96b1-4700-8bdb-721ebbb20ac5" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Barra superior | AppBar | tituloTela |
| Voltar | IconButton | Navigator.pop() |
| Personagens | ListView | listaPersonagens |
| Nome do ator | Text | Personagem.ator |
| Personagem | Text | Personagem.personagem |
| Descrição | Text | Personagem.descricao |
| Foto | Image.asset | Personagem.imagem |

---

<img width="351" height="438" alt="image" src="https://github.com/user-attachments/assets/c7eaf4d2-3ce0-481f-be80-70f39bb60a26" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Título | Text | pagina.titulo |
| Personagens | ListView | listaPersonagens |
| Nome do ator | Text | Personagem.ator |
| Personagem | Text | Personagem.personagem |
| Descrição | Text | Personagem.descricao |
| Foto | Image.asset | Personagem.imagem |

---

<img width="351" height="438" alt="image" src="https://github.com/user-attachments/assets/13ba47d1-8a8f-42b2-bc03-6e7dfbabb625" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Título | Text | pagina.titulo |
| Voltar | IconButton | Navigator.pop() |
| Personagens | ListView | listaPersonagens |
| Nome | Text | Personagem.ator |
| Personagem | Text | Personagem.personagem |
| Descrição | Text | Personagem.descricao |
| Foto | Image.asset | Personagem.imagem |

---

## exemplo do Json da página do elenco

```json
{
  "elenco": [
    {
      "ator": "Michael Keaton",
      "personagem": "Beetlejuice",
      "descricao": "Em português: 'Besouro Suco', um trocadilho com a estrela Betelgeuse. Um espírito zombeteiro com poderes fantásticos e autointitulado 'bio-exorcista', porém trapaceiro e desagradável.",
      "foto": "michael_keaton.jpg"
    },
```

---


## Aba Enredo (Terceira Tela)
### Nesta Tela Também está o botão de Retorno, no entanto somente ele

<img width="352" height="439" alt="image" src="https://github.com/user-attachments/assets/728562ef-c251-43a9-9dfe-55e05af89cd6" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Barra superior | AppBar | tituloTela |
| Voltar | IconButton | Navigator.pop() |
| Título | Text | Filme.titulo |
| Enredo | Text | Filme.enredo |
| Rolagem | SingleChildScrollView | child |
| Fundo | Container | BoxDecoration |

---

## exemplo do Json da página do enredo

```json
{
  "enredo": {
    "titulo": "Os Fantasmas se Divertem",
    "texto": "<texto>."
  }
}
```

---

## Aba Informações (Quarta Tela)
### Retornam os botões "Anterior" e "Posterior" para visualização das paginas, além do botão de Retorno

<img width="352" height="440" alt="image" src="https://github.com/user-attachments/assets/194aa6f8-3129-40b7-9c42-b84ffc6938f5" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Título | Text | Informacao.tituloSecao |
| Informações | Text | Informacao.nome / Informacao.valor |
| Voltar | IconButton | Navigator.pop() |
| Avançar | IconButton | Navegação |
| Conteúdo | SingleChildScrollView | child |

---

<img width="353" height="439" alt="image" src="https://github.com/user-attachments/assets/ff60885d-fd90-4df1-a06e-7d4c5245ca8a" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Título | Text | Informacao.tituloSecao |
| Direção | Text | Informacao.valor |
| Roteiro | Text | Informacao.valor |
| Produção | Text | Informacao.valor |
| Música | Text | Informacao.valor |
| Figurino | Text | Informacao.valor |
| Maquiagem | Text | Informacao.valor |


---


<img width="351" height="438" alt="image" src="https://github.com/user-attachments/assets/1bdd14d0-009d-45ae-b080-094d0961a8bd" />

### Widgets utilizados

| Elemento | Widget | Classe |
|---|---|---|
| Título | Text | Informacao.tituloSecao |
| Produção | Text | Informacao.valor |
| Distribuição | Text | Informacao.valor |
| Efeitos especiais | Text | Informacao.descricao |
| Trilha sonora | Text | Informacao.descricao |
| Reconhecimento | Text | Informacao.descricao |
| Rolagem | SingleChildScrollView | child |

## exemplo de Json da página das informações

```json
{
  "fichaTecnica": {
    "tituloOriginal": "Beetlejuice",
    "tituloBrasil": "Os Fantasmas se Divertem",
    "dataLancamento": "30 de março de 1988",
    "pais": "Estados Unidos",
    "generos": ["Comédia", "Fantasia"],
    "duracao": "1 hora e 32 minutos",
    "classificacaoOriginal": "Livre",
    "formato": "Filme colorido, 35 mm",
    "proporcaoTela": "1,85:1",
    "som": "Dolby Stereo"
  }
}
```

