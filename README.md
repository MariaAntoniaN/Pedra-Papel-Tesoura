# Pedra, Papel e Tesoura

> [Uma frase que descreve o objeto: «Um objeto que revela uma jogada aleatória de Pedra, Papel ou Tesoura quando deteta a aproximação de uma mão a menos de 20 cm, para proporcionar um duelo surpresa contra uma máquina física.»]

![Fotografia principal do protótipo](media/foto-principal.jpeg)

**Trio:** [Mafalda Carvalho] · [Maria Antónia Neves] · [Maria Inês Martins]
**Turma:** [TL]
**Design de Inovação · Exercício Final de Computação Física · ESELx 2026/27**


---

## a) Conceito / Motivação

Este objeto transforma o clássico jogo da Pedra, Papel ou Tesoura numa experiência física e mecânica, conferindo "personalidade" a um adversário robótico. Em vez de apresentar o resultado imediatamente num ecrã, o sistema esconde a sua jogada no interior de uma caixa fechada e só revela a face escolhida após detetar o gesto de aproximação do jogador, recriando a expectativa e o fator surpresa do jogo tradicional entre duas pessoas.<br>
Destina-se a qualquer pessoa, em contextos informais de lazer ou durante pausas de estudo ou trabalho, procurando despertar a curiosidade e provocar momentos de humor através de uma interação sem contacto físico.


## b) Referências

[Referências conceptuais, artísticas e de design que sustentam o conceito. Para cada uma: link ou imagem + uma frase sobre o que se retira dela.]

- **[Claude Shannon / The Ultimate Machine](https://youtu.be/gNa9v8Z7Rac?si=MktzS0L7I9v8Jlt_)** — caixas interativas que "respondem" fisicamente ao utilizador abrindo uma tampa com um mecanismo interno, criando a ilusão de intenção, autonomia e humor num objeto aparentemente inanimado.

- **[Jack-in-the-box](https://en.wikipedia.org/wiki/Jack-in-the-box)** — Sustenta a mecânica da antecipação e revelação: manter o elemento oculto numa estrutura fechada e libertá-lo apenas no momento certo para maximizar a surpresa do utilizador

![Referência visual](media/referencia-01.jpg)
![Referência visual](media/referencia-02.jpg)

## c) Inputs / Outputs

### Componentes

| Componente | Quantidade | Função no projeto | Input / Output |
|------------|-----------:|-------------------|----------------|
| Arduino UNO | 1 | Microcontrolador (MCU) | — |
| Sensor de distância ultrassônico v2.0 | 1 | Sentir a presença da mão | Input|
| Micro servo | 2 | 1 para abrir a tampa (pin 7) + 1 para rodar a caixa (pin 5) | Output |
| breadboard | 1 | Ligações e distribuição de alimentação | — |
| fios | 11 | Ligações de sinal e alimentação | — |
| cabo USB| 1 | Alimentação e comunicação com o computador  | — |


## Esquema do circuito

[Esquema desenhado (Tinkercad, Fritzing ou à mão) e/ou fotografia legível da montagem. Indicar os pinos usados.]

![Esquema do circuito](media/esquema.png)

| Pino do Arduino | Ligado a |
|-----------------|----------|
| GND | breadboard(+)|
| 5V | breadboard(-)|
| ~5 | Sensor de distância ultrassônico v2.0 (SIG) |
| ~6 | Micro servo (Caixa) (Sinal) |
| 7 | Micro servo (Tampa)(Sinal) |


## d) MCU + Algoritmo

### Como funciona

[Explicar a lógica: o que acontece no `setup()` (uma vez) e a cada volta do `loop()`. Pode ser texto, fluxograma ou pseudocódigo.]

```text
SE [condição, ex.: valor do sensor < limiar]
ENTÃO [ação, ex.: liga o LED]
SENÃO [ação, ex.: desliga o LED]


ANTES DO SETUP
Indicação dos pins aos quais os servos e o sensor estão ligados;  
Indicação do tempo e do ângulo de abertura e fecho da tampa; 
Criação de uma array de 3 ângulos em que o servo da caixa pode rodar.


SETUP
Associação dos servos aos pins (attach) e definição da posição inicial;
Uso de uma leitura analógica flutuante em A0 para criar aleatoriedade;
Início da comunicação série a 9600 bps para o Monitor Série;
Criação de uma função que mede a distância em centímetros.


LOOP
Mede a distância com a função anterior e envia o valor para o Monitor Série.
SE [houver uma leitura válida, maior que 0 cm, e a distância for menor ou igual a 20 cm] 
ENTÃO
Escolhe um ângulo aleatório entre 0, 90 e 180, diferente do último utilizado;
Roda o servo seletor para o ângulo escolhido e guarda esse ângulo;
Abre a tampa, numa ângulo de 60º;
Mantém a tampa aberta durante 3000 ms;
Fecha a tampa até ao ângulo de 0º;
Espera 1000 ms para voltar a repetir o ciclo.
SENÃO 
	Espera 100 ms e volta a medir.
```


### Calibração

[Valores lidos no Serial Monitor e limiares escolhidos.]

| Situação | Valor lido |
|----------|-----------:|
| Sensor não ativa | maior que 20 cm |
| Objeto próximo do sensor | menor ou igual a 20 cm |
| **Limiar escolhido** | **20 cm** |


### Código

O código está em [`src/main.cpp`](src/main.cpp) (projeto PlatformIO) e está comentado.

## e) Referências técnicas


- **[
Rock Paper Scissors Using Arduino UNO and Servo Motor || Rock Paper Scissors Game || Arduino Project ](https://youtu.be/ml_ZPaIL0-o?si=7RcAQRA4uthnS5Ye)** — Este tutorial foi utilizado como principal referência para o desenvolvimento deste projeto. Aproveitámos o circuito, na construção das estruturas de cartão e maior parte do código.

- **[DIY Mini Smart Dustbin Using Arduino | Automatic Lid Opens on Hand Detection!🗑✨](https://youtu.be/whoqckyTrw0?si=o_k-I60MCg_jW77m)** — Após a sugestão do professor de fazer com que os valores saíssem de uma caixa , utilizámos este tutorial como base para decidir como iríamos abrir a caixa. Aproveitámos a estrutura em cartão, o circuito e partes do código.


## Registo do protótipo

[Fotografias do protótipo e vídeo de demonstração (máx. 60 s).]

![Protótipo em uso](media/prototipo-01.jpeg)
![Protótipo em uso](media/prototipo-02.jpeg)
![Protótipo em uso](media/prototipo-04.jpeg)
![Protótipo em uso](media/prototipo-03.jpeg)
![Protótipo em uso](media/prototipo-05.jpeg)


**Vídeo:** [https://youtu.be/Yhw4aP_CGjk]

## Processo


- **Iteração 1:** Originalmente, focámo-nos em replicar o primeiro tutorial da referência, mas tivemos problemas em fazê-lo funcionar, porque o sensor de distância ultrassônico que o autor utilizava no vídeo era diferente do sensor que tínhamos disponível nas aulas. 
Só ao pedir ajuda ao ChatGPT é que percebemos o problema. 
Foi durante o período fora da aula, a partir do Tinkercad, que conseguimos solucionar o problema, ao pedir ao Gemini para modificar o código, de forma a utilizar apenas o pin “SIG”, em vez dos pins “TRIG” e “ECHO”.
Outro problema que o Tinkercad nos permitiu descobrir foi uma má conexão no breadboard, causada pela troca dos fios positivos e negativos.




- **Iteração 2:** Durante uma das aulas do projeto, o professor sugeriu-nos fazer com que os valores (Pedra, Papel e Tesoura) saíssem da caixa.
Assim, com base em vários vídeos que encontrámos na Internet, esboçámos três soluções diferentes para dar asas a esta ideia.


![Esboço de Ideias](media/ideias.jpeg)


Na primeira prosposta, utilizaríamos dois motores servo ( 1 para abrir a tampa da caixa + 1 para rodar entre os valores, reutilizando o prisma triangular do projeto original).
Seria uma caixa quadrada, com uma grande tampa.
Quando sentisse a presença de alguém , o  prisma iria rodar para um valor aleatório e a tampa iria abrir, fechando poucos segundos depois.
Na segunda proposta, utilizaríamos três a quatro motores ( 3 para elevar e abaixar um pau, cada um com um valor diferente + 1 ( opcional) para abrir a tampa)
Seria uma caixa retangular e não muito alta.
O código iria abrir a tampa com o servo e, poucos segundos depois, selecionaria um dos servos para levantar o pau.
Por fim, na terceira proposta, teríamos três caixas, cada uma com o respectivo motor. 
Cada caixa teria uma técnica de pop-up chamada abertura em L. Ao abrir a tampa, a imagem subiria juntamente com ela. Cada caixa teria um valor diferente.
O código selecionaria um dos motores para abrir a caixa e, ao abrir, apareceria a imagem.
Em grupo, chegámos à conclusão de que a primeira proposta era a melhor, pois utilizaríamos o mínimo de recursos e reaproveitaríamos o trabalho já feito.


- **Iteração 3:** Para desenvolver o código desta proposta, reaproveitámos o circuito e o código anteriores e baseámo-nos no código do segundo vídeo das referências. No entanto, o código não estava a funcionar corretamente, pelo que pedimos ajuda ao Gemini e descobrimos que estávamos a fazer a função incorretamente.
Ao verificar que tudo no Tinkercad funcionava corretamente, na aula, durante a montagem prática, deparámo-nos com outro problema.
O servo só rodava para duas das fases. Em vez de rodar para a terceira fase, rodava para o meio da primeira e da segunda fase.
Tentámos modificar o código, mas qualquer alteração que fizemos não demonstrava qualquer efeito.
Só ao rever o vídeo original é que nos apercebemos de que, na verdade, no produto final, em vez de ser um prisma triangular, como o autor ensinava a fazer, era um cubo.
Então, infelizmente, tivemos de refazer a “caixa” interior.
Também tivemos um pequeno problema com a tampa, porque o servo atirava-a para trás e nós queríamos que ficasse sempre presa ao servo, mas estava sempre a descolar-se. Por isso, a solução que arranjámos foi diminuir o ângulo de abertura de 90º para 60º.
Esta pequena alteração, ironicamente, solucionou o problema anteriormente descrito do servo interior, que passou a rodar corretamente para as três fases.


## Uso de IA

Para realizar este trabalho, utilizámos o ChatGPT e o Gemini para percebermos qual o erro que cometíamos quando não conseguíamos identificá-lo e como poderíamos solucioná-lo.
Os momentos em que os utilizámos estão indicados no ponto acima.


---

## Como reproduzir este projeto

1. Clonar o repositório e abri-lo no VSCode com a extensão **PlatformIO** (**PIO Home → Projects → Add Existing**).
2. Montar o circuito segundo o [esquema](#esquema-do-circuito).
3. Ligar o Arduino por USB e fazer **Upload**.
4. Abrir o **Serial Monitor** (9600 baud) para ver os valores lidos.

Guia completo: [Computação Física com Arduino](https://hacktoimprove.com/classes/Recursos/ComputacaoFisicaArduino/)
