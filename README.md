# MineShop — Gerenciamento de Inventário

Projeto acadêmico desenvolvido em equipe no curso de Segurança da Informação da Fatec. O sistema simula as negociações do Minecraft, com gerenciamento de inventário, compra e venda de itens e autenticação de usuários, utilizando Python e uma interface via terminal.

## Conceitos aplicados

- Programação modular, listas e dicionários;
- Busca linear e binária, Selection Sort e Merge Sort;
- Hashing SHA-256 e Cifra de César;
- Manipulação de arquivos CSV e TXT, validação de entradas e tratamento de exceções.

## Como executar

Abra o terminal na pasta que contém main.py e os arquivos CSV/TXT.

```bash
python3 main.py
```

No Windows, use `python main.py` ou `py main.py`.
Ao iniciar, o sistema solicita um único login antes da escolha entre Villager e Jogador.
Não é necessário instalar bibliotecas externas. O módulo de autenticação mantém
hashlib e os, que já estavam no código original do grupo.

## Arquivos

- main.py: menu principal e integração dos módulos.
- interface.py: menus e validação dos dados digitados.
- inventario.py: CRUD, compra, venda, coleta, descarte e leitura/gravação.
- busca_e_ordenacao.py: busca por ID, busca linear e binária, Selection Sort e Merge Sort.
- autenticacao.py: cadastro, login único para ambos os perfis e alteração de credenciais.
- criptografia.py: Cifra de César utilizada nos campos dos arquivos de inventário.
- inventario.csv: estoque do Villager.
- inventario_jogador.csv: inventário pessoal.
- esmeraldas.txt: saldo do jogador.
- disponibilidade_jogador.csv: ID e quantidade disponível para venda.
- login.txt: arquivo local de hashes das credenciais.

## Jogador

1. Ver produtos da loja
2. Comprar item com esmeraldas
3. Vender item por esmeraldas
4. Meu inventário
5. Coletar item para meu inventário
6. Remover item do meu inventário
7. Definir quantidade disponível para venda
8. Buscar produto
9. Voltar ao início

Itens adquiridos ou coletados começam com zero unidades disponíveis para venda.
A quantidade oferecida é definida pelo Jogador na opção 7.
A coleta é livre. Somente itens com oferta correspondente no Villager podem ser
vendidos, pelo preço vigente da loja. A venda aumenta o estoque do Villager.
O descarte não gera esmeraldas. A opção 7 não altera a quantidade total.

## Paginação

N: próxima; P: anterior; I: primeira; F: última; G: escolher página; V: voltar.
O alterna a ordem alfabética nas listagens gerais. C permite escolher um item
nas telas que oferecem essa opção.

## Armazenamento

Cada produto é armazenado em um dicionário cuja chave é o ID inteiro e cujo
valor é uma lista: [nome, quantidade, preço, encantado, encantamento].
O CSV tem seis campos separados por ponto e vírgula, sem cabeçalho.
Os campos do inventário são cifrados por Cifra de César, inclusive números,
ao salvar e decifrados ao carregar. A chave utilizada é 7.
Os inventários, o saldo e a disponibilidade são gravados apenas no encerramento
normal do programa. A alteração de login é gravada no momento da confirmação.

Se inventario.csv estiver ausente, o sistema oferece criar um inventário vazio.
Outros arquivos de dados ausentes ou inválidos são informados antes de interromper a sessão.
O salvamento usa open, for e write; não cria backups ou arquivos temporários.
Em caso de erro de escrita, alguns arquivos podem ter sido atualizados.
Execute sempre a partir da pasta do projeto.

## Escopo acadêmico

Foram priorizados listas, dicionários, funções, condicionais, repetições,
recursão, busca, ordenação, manipulação de arquivos e try/except.

## Considerações de segurança

A autenticação com SHA-256 e a Cifra de César foram utilizadas para fins de aprendizado. O SHA-256 isolado não é adequado para armazenar senhas, e a Cifra de César não oferece proteção criptográfica moderna. Em produção, seria necessário utilizar soluções como Argon2id para senhas e criptografia autenticada para dados sensíveis.
