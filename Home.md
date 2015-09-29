![LED Strand com Arduino](https://github.com/grupoarduinoeach/LEDStrand/blob/master/15.jpg)
# Teste da biblioteca NeoPixel.

### Apresentando o hardware e vídeo do resultado:
![LED Strand com Arduino](https://github.com/grupoarduinoeach/LEDStrand/blob/master/1.jpg)

[Assista ao vídeo!](https://www.youtube.com/watch?v=5U8oALxm-L0)

### Passos:
* Instalar a biblioteca [NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) segundo seu wiki; 
* Montar o circuito com os LEDs (solda à frente);
* Com o Arduíno desconectado do computador, conectar os LEDs;
* Conectar o Arduíno ao computador;
* Carregar sketch deste projeto;
* Compilar e enviar;
* Divirta-se!

## Detalhes que podem ser necessários

### Montagem do circuito:
obs.: Não destaque os LEDs.

* Escolher um LED como o primeiro da fila;
* Nos contatos 5V e GND da extremidade do primeiro LED solde um capacitor eletrolítico de 1000uF por ao menos 6,3V (recomendação na biblioteca NeoPixel) e fios para a alimentação do circuito;
* No contato DIN da extremidade do primeiro LED solde um resistor de 470 ohm, na outra ponta do resistor solde um fio para ligar ao arduino (recomendação na biblioteca NeoPixel);
* [soldar um fio de DOUT do primeiro da fila para o DIN do segundo da fila](https://github.com/grupoarduinoeach/LEDStrand/blob/master/6.jpg), do DOUT do segundo da fila no DIN do terceiro da fila e [assim por diante](https://github.com/grupoarduinoeach/LEDStrand/blob/master/8.jpg).
* Soldar juntos um contato gnd por LED;
* Soldar juntos um contato 5V por LED; 

Veja como ficou com os DOUT-DIN soldados, gnd soldados e 5V por soldar:
![Veja como ficou com os DOUT-DIN soldados, gnd soldados e 5V por soldar](https://github.com/grupoarduinoeach/LEDStrand/blob/master/10.jpg)

### Conexão no arduíno

* Conecte o fio que soldou em 5V dos LEDs em 5V do arduíno;
* Conecte o fio que soldou em gnd dos LEDs em GND do arduíno;
* Conecte o fio que soldou em DIN do primeiro LED no pino 6 (pino usado no exemplo);

## Diferença entre este sketch e o original:

Mudada a quantidade de LEDs de 60 para 10.

