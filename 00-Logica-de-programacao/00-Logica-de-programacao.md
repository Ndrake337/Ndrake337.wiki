# Lógica de programação

**Fundamentos**

## O que é Lógica?

* Origem na palavra grega **“logos”**, que significa razão, argumentação ou fala.
* Estudo criado por **Aristóteles**.
* Estabelece a **“forma correta” de pensar**.

## Algoritmos

Sequência de instruções/comandos para concluir um objetivo, ou seja, resolver um problema.

Podemos representar algoritmos de várias formas. Algumas das mais comuns são:

<div style="display: flex; gap: .5rem; align-items: flex-start;">

<div style="flex: 1;">

### Pseudocódigo

```text
início
    leia idade
    se idade >= 16 então
        escreva "Pode votar"
    senão
        escreva "Não pode votar"
    fim
```

</div>

<div style="flex: 1;">

### Fluxograma

<img src="assets/fluxograma.png" alt="Fluxograma do algoritmo de votação" />

</div>

<div style="flex: 1;">

### Código Fonte (Python)

```python
idade = int(input("Digite a idade: "))

if idade >= 16:
    print("Pode votar")
else:
    print("Não pode votar")
```

</div>

</div>

## Fluxograma
Uma forma de representar um algoritmo ótima para organizar o pensamento!

![alt text](assets/fluxograma2.png)

# Linguagens de Programação

## Pra que existem? 
Computadores são ferramentas que realizam cálculos muito mais rápido que seres humanos, porém apenas entendem Binário 

- 0 e 1
- True e False
- High e Low
- On and Off

Linguagens de programação existem para permitir que seres humanos se comuniquem com computadores de forma estruturada, compreensível e eficiente. visto a complexidade que seria gerar comandos em binários.

## Tipos de Linguagem
| Exemplo | C | HTML | SQL |
|---|---|---|---|
| **Tipo de linguagem** | Linguagem de programação | Linguagem de marcação | Linguagem de consulta declarativa |
| **Objetivo** | Executar lógica e controlar hardware | Estruturar conteúdo para a web | Consultar, inserir e manipular dados em bancos |
| **Executa ações/lógica?** | Sim | Não | Sim (mas declarativamente) |
| **Fluxo de controle (if, for, etc)?** | Sim | Não | Limitado (existem IF, CASE, mas não loops clássicos) |
| **Manipula dados/variáveis?** | Sim | Não | Sim (dados, mas não variáveis tradicionais) |
| **Programável/algorítmica?** | Sim (imperativa) | Não | Parcialmente (declarativa) |
| **Gera programas executáveis?** | Sim | Não | Não (é executada por um sistema de banco de dados) |

 <div style="display: flex; flex-direction: row; gap: .5rem;">
 
 ![alt text](assets/Linguagem-Compilada.png)
 
 ![alt text](assets/Linguagem-Interpretada.png)
 </div>

### Vantagens e desvantagens

#### Compiladas
- Velocidade de execução
- Dependência do SO
- Necessidade de compilar a cada alteração
- Código fonte secreto após compilado

#### Interpretadas
- Mais lentas
- independência do SO
- Código fonte sempre livre

## Força e Tipagem nas Linguagens de Programação
![alt text](assets/diagrama-linguagens.png)

### Tipagem Estática vs. Dinâmica (Eixo horizontal):
- Estática: a verificação de tipos ocorre em tempo de compilação (ex: C, Java, C#).

- Dinâmica: a verificação de tipos ocorre em tempo de execução (ex: Python, Ruby, JavaScript).
### Tipagem Forte vs. Fraca (Eixo vertical):
- Forte: linguagens com restrições rígidas de conversão entre tipos (ex: Python, Java, Haskell).
- Fraca: linguagens que permitem conversões implícitas e permissivas, mesmo entre tipos incompatíveis (ex: JavaScript, C, BASIC).

Próximo: [FastAPI](../037-FastAPI/037-FastAPI)
