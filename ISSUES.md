# Issues sugeridas para GitHub

1. **Implementar BM25**
   - Melhorar ranking do índice
   - Adicionar ponderação por campo (title > description)

2. **Adicionar API HTTP**
   - Usar `actix-web` ou `warp`
   - Endpoints: /search, /add_product, /get_product

3. **Persistência do índice**
   - Integrar `sled` para salvar postings lists
   - Snapshot automático

4. **Cache de resultados**
   - Implementar LRU para queries populares
   - Melhorar performance

5. **Testes de integração**
   - Validar resultados e ranking
   - Testar latência com dataset de 1000+ produtos
