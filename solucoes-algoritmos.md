# Prática de Algoritmos

## Descrições narrativas

1. Café coado — aqueça a água, coloque o filtro e o pó no suporte, despeje a água aos poucos e sirva quando terminar de coar.
2. Despertador — abra Relógio, adicione um alarme, escolha hora, dias e som, salve e confirme que está ativo.
3. Computador — confira a alimentação, pressione o botão de energia, aguarde a inicialização e entre na conta.
4. Celular — conecte o carregador à tomada e ao celular. Confira o indicador de carga. Desconecte ao atingir o nível desejado.
5. Filme — ligue o aparelho, abra o serviço, selecione o filme, configure áudio e legenda e inicie.
6. Planta — verifique a umidade do solo. Se a planta precisar de água, regue devagar e deixe o excesso drenar.
7. Pipoca — aqueça óleo e milho numa panela tampada. Quando os estouros ficarem espaçados, desligue e espere antes de abrir.
8. Reunião — abra o convite, acesse o link, teste áudio e câmera, clique para entrar e aguarde a admissão se necessário.
9. Lista semanal — reúna as tarefas, anote prazos, divida as maiores em etapas e distribua o trabalho entre os dias.
10. Vídeo do Diego — abra o YouTube, busque o canal da Rocketseat e o assunto, confira o canal e o apresentador e dê play.

## Fluxogramas

```mermaid
flowchart TD
  A([Início]) --> B[/Ler N/]
  B --> C[D ← 2 × N]
  C --> D[/Mostrar D/]
  D --> E([Fim])
```

```mermaid
flowchart TD
  A([Início]) --> B[/Ler N/]
  B --> C{"N < 10?"}
  C -->|Sim| D[/Mostrar menor que 10/]
  C -->|Não| E[/Mostrar igual ou maior que 10/]
  D --> F([Fim])
  E --> F
```

```mermaid
flowchart TD
  A([Início]) --> B[i ← 1]
  B --> C{"i ≤ 5?"}
  C -->|Sim| D[/Mostrar i/]
  D --> E[i ← i + 1]
  E --> C
  C -->|Não| F([Fim])
```

## Pseudocódigo

```text
1. LEIA n. ESCREVA n.
2. LEIA a, b. ESCREVA a + b.
3. PARA i DE 1 ATÉ 10 FAÇA ESCREVA i. FIM PARA.
4. LEIA n. SE n MOD 2 = 0 ENTÃO ESCREVA Par SENÃO ESCREVA Ímpar. FIM SE.
5. LEIA n. SE n > 0 ESCREVA Positivo SENÃO SE n < 0 ESCREVA Negativo SENÃO ESCREVA Zero. FIM SE.
6. LEIA a, b, c. média ← (a + b + c) / 3. ESCREVA média.
7. LEIA média. SE média ≥ 5 ESCREVA Aprovado SENÃO ESCREVA Reprovado. FIM SE.
8. LEIA a, b. SE a > b ESCREVA a SENÃO SE b > a ESCREVA b SENÃO ESCREVA Iguais. FIM SE.
9. PARA n DE 3 ATÉ 30 COM PASSO 3 FAÇA ESCREVA n. FIM PARA.
10. PARA n DE 10 ATÉ 1 COM PASSO -1 FAÇA ESCREVA n. FIM PARA.
```
