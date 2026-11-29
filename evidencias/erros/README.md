# Casos de falha

Imagens geradas automaticamente a partir dos resultados gravados no banco
(`python -m src.cli erros <execuções>`). Cada imagem informa no rodapé a
execução e o resultado de origem. A coluna **Causa provável** é preenchida
pelo grupo após analisar cada caso (exigência da evidência 6).

| Tipo | Quantidade |
|---|---|
| Falha de execução tratada | 1 |
| Modelo respondeu errado | 27 |
| Juiz divergiu do humano | 0 |
| Baseline divergiu do humano | 0 |
| Juiz e baseline divergem: avaliar à mão | 8 |

| Imagem | Execução | Caso | Modelo | Prompt | Tipos | Resposta do modelo | Causa provável |
|---|---|---|---|---|---|---|---|
| [erro_exec2_C020_modelo_errou.png](erro_exec2_C020_modelo_errou.png) | 2 | C020 | gemma3:4b | v1 | Modelo respondeu errado | O resultado de "Py" * 3 em Python é 30. Isso ocorre porque "Py" é int… | _a preencher_ |
| [erro_exec2_C036_revisar.png](erro_exec2_C036_revisar.png) | 2 | C036 | gemma3:4b | v1 | Juiz e baseline divergem: avaliar à mão | Uma árvore com 10 vértices tem 10 * 9 / 2 = 45 arestas. Isso ocorre p… | _a preencher_ |
| [erro_exec2_C046_modelo_errou.png](erro_exec2_C046_modelo_errou.png) | 2 | C046 | gemma3:4b | v1 | Modelo respondeu errado | Normalmente, utiliza-se uma árvore binária de busca auto-balanceada, … | _a preencher_ |
| [erro_exec2_C067_revisar.png](erro_exec2_C067_revisar.png) | 2 | C067 | gemma3:4b | v1 | Juiz e baseline divergem: avaliar à mão | O comando Git que registra as alterações preparadas no histórico é `g… | _a preencher_ |
| [erro_exec2_C074_modelo_errou.png](erro_exec2_C074_modelo_errou.png) | 2 | C074 | gemma3:4b | v1 | Modelo respondeu errado | CI significa Controle de Versão em engenharia de software. É um proce… | _a preencher_ |
| [erro_exec2_C098_modelo_errou.png](erro_exec2_C098_modelo_errou.png) | 2 | C098 | gemma3:4b | v1 | Modelo respondeu errado | A estatística que mede a concordância entre dois avaliadores, descont… | _a preencher_ |
| [erro_exec3_C020_modelo_errou.png](erro_exec3_C020_modelo_errou.png) | 3 | C020 | llama3.2:3b | v1 | Modelo respondeu errado | O resultado de "Py" * 3 em Python é 'PyPy'. | _a preencher_ |
| [erro_exec3_C025_modelo_errou.png](erro_exec3_C025_modelo_errou.png) | 3 | C025 | llama3.2:3b | v1 | Modelo respondeu errado | O arquivo `.py` é o que marca um diretório como pacote Python. | _a preencher_ |
| [erro_exec3_C038_revisar.png](erro_exec3_C038_revisar.png) | 3 | C038 | llama3.2:3b | v1 | Juiz e baseline divergem: avaliar à mão | A estrutura de dados auxiliar usada na busca em largura (BFS) é a fil… | _a preencher_ |
| [erro_exec3_C044_modelo_errou.png](erro_exec3_C044_modelo_errou.png) | 3 | C044 | llama3.2:3b | v1 | Modelo respondeu errado | Essa técnica é conhecida como "Divisão e Conquista" ou "Divisão de Pr… | _a preencher_ |
| [erro_exec3_C046_modelo_errou.png](erro_exec3_C046_modelo_errou.png) | 3 | C046 | llama3.2:3b | v1 | Modelo respondeu errado | A estrutura de dados mais comum para implementar filas de prioridade … | _a preencher_ |
| [erro_exec3_C048_modelo_errou.png](erro_exec3_C048_modelo_errou.png) | 3 | C048 | llama3.2:3b | v1 | Modelo respondeu errado | A estrutura que usa uma função para mapear chaves em posições de um v… | _a preencher_ |
| [erro_exec3_C049_modelo_errou.png](erro_exec3_C049_modelo_errou.png) | 3 | C049 | llama3.2:3b | v1 | Modelo respondeu errado | A recursão é uma técnica de programação em que um algoritmo é dividid… | _a preencher_ |
| [erro_exec3_C064_modelo_errou.png](erro_exec3_C064_modelo_errou.png) | 3 | C064 | llama3.2:3b | v1 | Modelo respondeu errado | API significa Arquitetura de Interface de Programação, que é uma cama… | _a preencher_ |
| [erro_exec3_C067_modelo_errou.png](erro_exec3_C067_modelo_errou.png) | 3 | C067 | llama3.2:3b | v1 | Modelo respondeu errado | O comando Git que registra as alterações preparadas (staged) é `git a… | _a preencher_ |
| [erro_exec3_C076_revisar.png](erro_exec3_C076_revisar.png) | 3 | C076 | llama3.2:3b | v1 | Juiz e baseline divergem: avaliar à mão | O comando Git que baixa as alterações do remoto e as integra à branch… | _a preencher_ |
| [erro_exec3_C078_revisar.png](erro_exec3_C078_revisar.png) | 3 | C078 | llama3.2:3b | v1 | Juiz e baseline divergem: avaliar à mão | O sistema de orquestração de containers conhecido como Kubernetes foi… | _a preencher_ |
| [erro_exec3_C079_modelo_errou.png](erro_exec3_C079_modelo_errou.png) | 3 | C079 | llama3.2:3b | v1 | Modelo respondeu errado | O componente PATCH deve ser incrementado quando há uma mudança incomp… | _a preencher_ |
| [erro_exec3_C094_modelo_errou.png](erro_exec3_C094_modelo_errou.png) | 3 | C094 | llama3.2:3b | v1 | Modelo respondeu errado | A média harmônica é uma métrica utilizada para combinar a precisão e … | _a preencher_ |
| [erro_exec3_C096_modelo_errou.png](erro_exec3_C096_modelo_errou.png) | 3 | C096 | llama3.2:3b | v1 | Modelo respondeu errado | A arquitetura de rede neural apresentada no artigo "Attention Is All … | _a preencher_ |
| [erro_exec3_C099_falha_execucao.png](erro_exec3_C099_falha_execucao.png) | 3 | C099 | llama3.2:3b | v1 | Falha de execução tratada | Uma resposta incorreta ou inventada apresentada com confiança por um … | _a preencher_ |
| [erro_exec3_C100_modelo_errou.png](erro_exec3_C100_modelo_errou.png) | 3 | C100 | llama3.2:3b | v1 | Modelo respondeu errado | O parâmetro de geração que controla a aleatoriedade das respostas de … | _a preencher_ |
| [erro_exec4_C017_revisar.png](erro_exec4_C017_revisar.png) | 4 | C017 | qwen2.5:3b | v1 | Juiz e baseline divergem: avaliar à mão | 10 / 4 em Python 3 resulta em 2.5. | _a preencher_ |
| [erro_exec4_C027_revisar.png](erro_exec4_C027_revisar.png) | 4 | C027 | qwen2.5:3b | v1 | Juiz e baseline divergem: avaliar à mão | 0.1 + 0.2 != 0.3, imprime False. | _a preencher_ |
| [erro_exec4_C028_modelo_errou.png](erro_exec4_C028_modelo_errou.png) | 4 | C028 | qwen2.5:3b | v1 | Modelo respondeu errado | 3 | _a preencher_ |
| [erro_exec4_C044_revisar.png](erro_exec4_C044_revisar.png) | 4 | C044 | qwen2.5:3b | v1 | Juiz e baseline divergem: avaliar à mão | Essa técnica se chama Memoização. | _a preencher_ |
| [erro_exec4_C045_modelo_errou.png](erro_exec4_C045_modelo_errou.png) | 4 | C045 | qwen2.5:3b | v1 | Modelo respondeu errado | O algoritmo de ordenação que divide a lista ao meio, ordena cada meta… | _a preencher_ |
| [erro_exec4_C048_modelo_errou.png](erro_exec4_C048_modelo_errou.png) | 4 | C048 | qwen2.5:3b | v1 | Modelo respondeu errado | Essa estrutura se chama Array of Pointers. | _a preencher_ |
| [erro_exec4_C067_modelo_errou.png](erro_exec4_C067_modelo_errou.png) | 4 | C067 | qwen2.5:3b | v1 | Modelo respondeu errado | O comando Git que registra as alterações preparadas no histórico é o … | _a preencher_ |
| [erro_exec4_C077_modelo_errou.png](erro_exec4_C077_modelo_errou.png) | 4 | C077 | qwen2.5:3b | v1 | Modelo respondeu errado | docker container list | _a preencher_ |
| [erro_exec4_C085_modelo_errou.png](erro_exec4_C085_modelo_errou.png) | 4 | C085 | qwen2.5:3b | v1 | Modelo respondeu errado | O tipo de JOIN que retorna apenas as linhas com correspondência nas d… | _a preencher_ |
| [erro_exec4_C090_modelo_errou.png](erro_exec4_C090_modelo_errou.png) | 4 | C090 | qwen2.5:3b | v1 | Modelo respondeu errado | A propriedade ACID que garante que uma transação é executada por comp… | _a preencher_ |
| [erro_exec4_C097_modelo_errou.png](erro_exec4_C097_modelo_errou.png) | 4 | C097 | qwen2.5:3b | v1 | Modelo respondeu errado | A unidade básica de texto processada por um LLM é a frase. | _a preencher_ |
| [erro_exec4_C098_modelo_errou.png](erro_exec4_C098_modelo_errou.png) | 4 | C098 | qwen2.5:3b | v1 | Modelo respondeu errado | Esta estatística é chamada de Cronbach's alpha. | _a preencher_ |
| [erro_exec4_C099_modelo_errou.png](erro_exec4_C099_modelo_errou.png) | 4 | C099 | qwen2.5:3b | v1 | Modelo respondeu errado | Isso é conhecido como uma "gambiarra" ou "gambit". | _a preencher_ |
| [erro_exec4_C100_modelo_errou.png](erro_exec4_C100_modelo_errou.png) | 4 | C100 | qwen2.5:3b | v1 | Modelo respondeu errado | O parâmetro de geração que controla a aleatoriedade das respostas de … | _a preencher_ |
