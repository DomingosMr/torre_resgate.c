# torre_resgate.c
/*
  Trabalho – Módulo de organização dos componentes da torre de fuga

  Funcionalidades implementadas:

  - Struct Componente { nome, tipo, prioridade }
  - Cadastro de até 20 componentes
  - Bubble sort por NOME (string)
  - Insertion sort por TIPO (string)
  - Selection sort por PRIORIDADE (int)
  - Busca binária por NOME (após ordenação por nome)
  - Contagem de comparações de cada algoritmo de ordenação
  - Medição de tempo com clock()
  - Menu interativo para escolher estratégia

  Bibliotecas: stdio.h, stdlib.h, string.h, time.h
*/

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define MAX_NOME 30
#define MAX_TIPO 20
#define MAX_COMPONENTES 20

/* Struct que representa um componente da torre de fuga */
typedef struct {
    char nome[MAX_NOME];
    char tipo[MAX_TIPO];
    int prioridade;   // 1 a 10
} Componente;

/* ---------- PROTÓTIPOS ---------- */

void limparBufferEntrada();
void lerString(char *destino, int tamanho);
void cadastrarComponentes(Componente componentes[], int *qtd);

void mostrarComponentes(Componente componentes[], int qtd);

long bubbleSortNome(Componente componentes[], int qtd);
long insertionSortTipo(Componente componentes[], int qtd);
long selectionSortPrioridade(Componente componentes[], int qtd);

int buscaBinariaPorNome(Componente componentes[], int qtd, char chave[], long *comparacoes);

void copiarVetor(Componente origem[], Componente destino[], int qtd);

void medirTempoOrdenacao(long (*funcOrdenacao)(Componente[], int),
                         Componente componentesOriginais[], int qtd,
                         const char* nomeAlgoritmo);

/* ---------- FUNÇÕES AUXILIARES DE ENTRADA ---------- */

/* Limpa o buffer do teclado após uso de scanf */
void limparBufferEntrada() {
    int c;
    while ((c = getchar()) != '\n' && c != EOF) {}
}

/*
   Lê uma string com segurança usando fgets, removendo o '\n' do final
*/
void lerString(char *destino, int tamanho) {
    if (fgets(destino, tamanho, stdin) != NULL) {
        size_t len = strlen(destino);
        if (len > 0 && destino[len-1] == '\n') {
            destino[len-1] = '\0';
        }
    }
}

/* ---------- CADASTRO ---------- */

/*
   Permite cadastrar até MAX_COMPONENTES componentes.
   Preenche nome, tipo e prioridade.
*/
void cadastrarComponentes(Componente componentes[], int *qtd) {
    int n;
    printf("Quantos componentes deseja cadastrar (max %d)? ", MAX_COMPONENTES);
    scanf("%d", &n);
    limparBufferEntrada();

    if (n < 1) {
        printf("Quantidade invalida. Nenhum componente cadastrado.\n");
        *qtd = 0;
        return;
    }
    if (n > MAX_COMPONENTES) {
        n = MAX_COMPONENTES;
        printf("Quantidade reduzida para %d.\n", n);
    }

    for (int i = 0; i < n; i++) {
        printf("\nComponente %d:\n", i+1);

        printf("Nome: ");
        lerString(componentes[i].nome, MAX_NOME);

        printf("Tipo (ex: controle, suporte, propulsao): ");
        lerString(componentes[i].tipo, MAX_TIPO);

        printf("Prioridade (1 a 10): ");
        scanf("%d", &componentes[i].prioridade);
        limparBufferEntrada();

        if (componentes[i].prioridade < 1) componentes[i].prioridade = 1;
        if (componentes[i].prioridade > 10) componentes[i].prioridade = 10;
    }

    *qtd = n;
}

/* ---------- EXIBIÇÃO ---------- */

/*
   Mostra a lista de componentes formatada.
*/
void mostrarComponentes(Componente componentes[], int qtd) {
    if (qtd == 0) {
        printf("Nenhum componente cadastrado.\n");
        return;
    }

    printf("\n--- COMPONENTES ---\n");
    for (int i = 0; i < qtd; i++) {
        printf("%2d) Nome: %-20s | Tipo: %-12s | Prioridade: %d\n",
               i+1,
               componentes[i].nome,
               componentes[i].tipo,
               componentes[i].prioridade);
    }
    printf("-------------------\n");
}

/* ---------- FUNÇÕES DE CÓPIA ---------- */

/*
   Copia um vetor de componentes para outro.
   Útil para testar diferentes algoritmos de ordenação
   sem destruir o vetor original.
*/
void copiarVetor(Componente origem[], Componente destino[], int qtd) {
    for (int i = 0; i < qtd; i++) {
        destino[i] = origem[i];
    }
}

/* ---------- ALGORITMOS DE ORDENAÇÃO ---------- */

/*
   Bubble sort por NOME (string).
   Retorna o número de comparações realizadas.
*/
long bubbleSortNome(Componente componentes[], int qtd) {
    long comparacoes = 0;
    int trocou;

    for (int i = 0; i < qtd - 1; i++) {
        trocou = 0;
        for (int j = 0; j < qtd - 1 - i; j++) {
            comparacoes++;
            if (strcmp(componentes[j].nome, componentes[j+1].nome) > 0) {
                Componente temp = componentes[j];
                componentes[j] = componentes[j+1];
                componentes[j+1] = temp;
                trocou = 1;
            }
        }
        if (!trocou) {
            break;
        }
    }

    return comparacoes;
}

/*
   Insertion sort por TIPO (string).
   Retorna o número de comparações.
*/
long insertionSortTipo(Componente componentes[], int qtd) {
    long comparacoes = 0;

    for (int i = 1; i < qtd; i++) {
        Componente chave = componentes[i];
        int j = i - 1;

        while (j >= 0) {
            comparacoes++;
            if (strcmp(componentes[j].tipo, chave.tipo) > 0) {
                componentes[j+1] = componentes[j];
                j--;
            } else {
                break;
            }
        }
        componentes[j+1] = chave;
    }

    return comparacoes;
}

/*
   Selection sort por PRIORIDADE (int).
   Retorna o número de comparações.
*/
long selectionSortPrioridade(Componente componentes[], int qtd) {
    long comparacoes = 0;

    for (int i = 0; i < qtd - 1; i++) {
        int indiceMenor = i;
        for (int j = i + 1; j < qtd; j++) {
            comparacoes++;
            if (componentes[j].prioridade < componentes[indiceMenor].prioridade) {
                indiceMenor = j;
            }
        }
        if (indiceMenor != i) {
            Componente temp = componentes[i];
            componentes[i] = componentes[indiceMenor];
            componentes[indiceMenor] = temp;
        }
    }

    return comparacoes;
}

/* ---------- BUSCA BINÁRIA ---------- */

/*
   Busca binária por NOME.
   OBS: Só funciona corretamente se o vetor estiver ORDENADO por NOME antes.
   Retorna o índice do elemento encontrado ou -1.
   Também preenche o número de comparações usadas.
*/
int buscaBinariaPorNome(Componente componentes[], int qtd, char chave[], long *comparacoes) {
    int inicio = 0;
    int fim = qtd - 1;
    *comparacoes = 0;

    while (inicio <= fim) {
        int meio = (inicio + fim) / 2;
        (*comparacoes)++;

        int cmp = strcmp(chave, componentes[meio].nome);

        if (cmp == 0) {
            return meio;
        } else if (cmp < 0) {
            fim = meio - 1;
        } else {
            inicio = meio + 1;
        }
    }

    return -1; // não encontrado
}

/* ---------- MEDIÇÃO DE TEMPO ---------- */

/*
   Executa um algoritmo de ordenação em uma cópia do vetor original,
   conta comparações e mede o tempo de execução com clock().
*/
void medirTempoOrdenacao(long (*funcOrdenacao)(Componente[], int),
                         Componente componentesOriginais[], int qtd,
                         const char* nomeAlgoritmo) {
    if (qtd == 0) {
        printf("Nao ha componentes para ordenar.\n");
        return;
    }

    Componente copia[MAX_COMPONENTES];
    copiarVetor(componentesOriginais, copia, qtd);

    clock_t inicio = clock();
    long comps = funcOrdenacao(copia, qtd);
    clock_t fim = clock();

    double tempoSegundos = (double)(fim - inicio) / CLOCKS_PER_SEC;

    printf("\nAlgoritmo: %s\n", nomeAlgoritmo);
    printf("Comparacoes: %ld\n", comps);
    printf("Tempo de execucao: %.6f segundos\n", tempoSegundos);
    printf("Resultado da ordenacao:\n");
    mostrarComponentes(copia, qtd);
}

/* ---------- MAIN / MENU ---------- */

int main() {
    Componente componentes[MAX_COMPONENTES];
    int qtdComponentes = 0;

    int opcao;
    int ordenadoPorNome = 0; // flag para saber se já ordenou por nome

    do {
        printf("\n=== MENU TORRE DE FUGA ===\n");
        printf("1 - Cadastrar componentes\n");
        printf("2 - Mostrar componentes\n");
        printf("3 - Bubble sort por NOME\n");
        printf("4 - Insertion sort por TIPO\n");
        printf("5 - Selection sort por PRIORIDADE\n");
        printf("6 - Busca binaria por NOME (precisa estar ordenado por NOME)\n");
        printf("0 - Sair\n");
        printf("Escolha uma opcao: ");
        scanf("%d", &opcao);
        limparBufferEntrada();

        switch (opcao) {
            case 1:
                cadastrarComponentes(componentes, &qtdComponentes);
                ordenadoPorNome = 0; // após novo cadastro, não está mais ordenado
                break;

            case 2:
                mostrarComponentes(componentes, qtdComponentes);
                break;

            case 3: {
                // Ordenar por nome usando bubble sort, medindo desempenho
                medirTempoOrdenacao(bubbleSortNome, componentes, qtdComponentes,
                                    "Bubble sort (ordenacao por NOME)");
                // Também atualiza o vetor principal para ficar ordenado por nome
                // se quiser que o estado do jogo de fato mude
                long compsDireto = bubbleSortNome(componentes, qtdComponentes);
                (void)compsDireto; // só para não dar warning
                ordenadoPorNome = 1;
                break;
            }

            case 4:
                medirTempoOrdenacao(insertionSortTipo, componentes, qtdComponentes,
                                    "Insertion sort (ordenacao por TIPO)");
                break;

            case 5:
                medirTempoOrdenacao(selectionSortPrioridade, componentes, qtdComponentes,
                                    "Selection sort (ordenacao por PRIORIDADE)");
                break;

            case 6: {
                if (!ordenadoPorNome) {
                    printf("Para usar busca binaria por NOME, primeiro ordene por NOME (opcao 3).\n");
                    break;
                }
                if (qtdComponentes == 0) {
                    printf("Nao ha componentes cadastrados.\n");
                    break;
                }

                char chave[MAX_NOME];
                printf("Digite o nome exato do componente-chave que deseja buscar: ");
                lerString(chave, MAX_NOME);

                long comparacoesBusca = 0;
                int pos = buscaBinariaPorNome(componentes, qtdComponentes, chave, &comparacoesBusca);

                printf("\nBusca Binaria por Nome\n");
                printf("Comparacoes realizadas: %ld\n", comparacoesBusca);

                if (pos >= 0) {
                    printf("Componente encontrado na posicao %d da lista ordenada.\n", pos+1);
                    printf("Nome: %s | Tipo: %s | Prioridade: %d\n",
                           componentes[pos].nome,
                           componentes[pos].tipo,
                           componentes[pos].prioridade);
                    printf(">> Componente-chave presente! Torre pode ser ativada.\n");
                } else {
                    printf("Componente NAO encontrado. Torre nao pode ser ativada.\n");
                }
                break;
            }

            case 0:
                printf("Saindo...\n");
                break;

            default:
                printf("Opcao invalida.\n");
        }

    } while (opcao != 0);

    return 0;
}
