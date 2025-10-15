# Sistema de Busca Otimizado para Catálogo de Produtos - MegaStore

## Descrição do Projeto
Este projeto implementa um sistema de busca otimizado para o catálogo de produtos da **MegaStore**, uma empresa de e-commerce com milhões de produtos.  
O sistema permite:
- Indexar produtos de forma eficiente usando um **inverted index**.
- Realizar buscas rápidas e precisas por nome, descrição ou outros campos.
- Lidar com grandes volumes de dados, garantindo escalabilidade.
- Fornecer resultados ordenados por relevância.

## Tecnologias Utilizadas
- **Linguagem de programação:** Rust (edition 2021)
- **Crates / Bibliotecas:**
  - `serde` e `serde_json` – para serialização de dados
  - `regex` – para tokenização de texto
  - `lru` – cache de resultados
  - `sled` – persistência opcional do índice
- **Ferramentas de teste:** `cargo test`, `criterion` (benchmark)
- **Controle de versão:** GitHub

## Como Executar o Sistema de Busca
1. Certifique-se de ter o Rust instalado ([rustup.rs](https://rustup.rs)).
2. Clone o repositório:
```bash
git clone <URL_DO_REPOSITORIO>
cd megastore_search
```
3. Compile o projeto:
```bash
cargo build --release
```
4. Execute o sistema de busca:
```bash
cargo run --release -- "consulta"
```
Substitua `"consulta"` pelo termo que deseja buscar no catálogo.

## Como Executar os Testes
- Testes unitários:
```bash
cargo test
```
- Testes de benchmark (opcional):
```bash
cargo bench
```

## Exemplos de Uso
```bash
cargo run --release -- "smartphone"
cargo run --release -- "fone de ouvido"
cargo run --release -- "notebook gamer"
```

## Arquitetura do Sistema
- **Indexer:** Responsável por tokenizar e indexar os produtos.
- **Inverted Index:** Estrutura central que mapeia termos para listas de documentos (postings lists).
- **Document Store:** Armazena os metadados de cada produto.
- **Query Engine:** Recupera documentos relevantes e calcula relevância.
- **Persistência:** Opcional via `sled` para salvar o índice no disco.
- **CLI:** Interface para inserir consultas e exibir resultados.

## Algoritmos e Estruturas de Dados Utilizados
- **HashMap<String, Vec<Posting>>:** Mapeia cada termo para sua lista de documentos.
- **Vec<Posting>:** Armazena o `doc_id` e frequência do termo (TF).
- **Tokenização:** Separação por caracteres não alfanuméricos e normalização para minúsculas.
- **Busca AND:** Interseção das postings lists dos termos da consulta.
- **Ranking:** Soma de TF para ordenar os resultados.
- Futuro: implementação de **BM25** para melhorar relevância.

## Considerações sobre Desempenho e Escalabilidade
- O sistema foi testado com múltiplos milhares de produtos.
- Busca em memória tem baixa latência e O(1) por termo.
- Pode ser escalado usando **sharding** por hash de termos.
- Persistência via `sled` garante recuperação rápida após reinício.
- Cache LRU para consultas populares melhora performance de acesso frequente.

## Contribuições
- Pull requests são bem-vindos!
- Abra issues para sugerir melhorias ou relatar bugs.
- Siga a estrutura de código existente para manter a consistência.

## Licença
Este projeto está licenciado sob a **MIT License**. Consulte o arquivo `LICENSE` para mais detalhes.
