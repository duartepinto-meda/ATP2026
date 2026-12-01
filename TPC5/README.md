## Autor

*Nome:* José Duarte de Oliveira Pinto

*ID:* A110647

<img width="1024" height="1536" alt="43fdd77d-686a-4230-8051-1f85f521d8a3" src="https://github.com/user-attachments/assets/0f372d65-5e8d-47dd-9e7b-c7a48df55f1f" />


## Resumo
O TPC5 consistiu no desenvolvimento em Python de uma aplicação interativa orientada por menu para a gestão de alunos e turmas, combinando estruturas de dados em memória (listas e tuplos) com persistência em memória secundária através de ficheiros de texto. A modelação da informação baseou-se na representação de cada aluno como um tuplo contendo o nome, o identificador e uma lista com as três componentes de avaliação (notaTPC, notaProj, notaTeste), agrupados numa lista principal que representa a turma. A aplicação permite criar uma nova turma, inserir alunos, listar todos os registos existentes, pesquisar um aluno específico pelo seu identificador, bem como guardar e carregar o estado da turma em formato tabular delimitado por ponto e vírgula (";"). A nível de estruturação, o programa foi desenvolvido de forma modular e com ciclos controlados exclusivamente por condições de paragem naturais e variáveis lógicas (booleanas), cumprindo as boas práticas ao evitar comandos de interrupção forçada, tendo sido validado através da criação e gestão de uma turma de teste com 5 alunos.

## Resultados

[TPC5.ipynb](https://github.com/user-attachments/files/35685141/TPC5.ipynb)

**Conteúdo do ficheiro Gestão.txt gerado:**
```text
Duarte;A110647;18.0;14.0;11.0
Sofia;A111746;19.0;14.0;13.0
Margarida;A112324;19.0;14.0;12.0
Diogo;A111567;18.0;14.0;11.0
Luís;A109213;17.0;14.0;15.0
