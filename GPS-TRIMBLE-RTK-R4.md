## MÉTODOS DE POSICIONAMENTO - GPS 

O GPS possui 3 métodos para calcular a posição do receptor, sendo eles:

### Absoluto
Utiliza o receptor isoldado, realizando medições de pseudodistância sem nenhum tipo de correção.

### Relativo
O  método de posicionamento relativo é aquele em que as observações são realizadas por, pelo menos, dois receptores GPS, sendo um instalado em um local cujas coordenadas são conhecidas (estação de referência) e outro nos pontos a determinar (estação móvel), formando assim um vetor ou linha de base. Para o cálculo do vetor formado são usadas as equações da pseudodistância através do código e da fase portadora.

### Diferencial 

O posicionamento diferencial (DGPS) consiste no posicionamento de uma estação móvel, por meio de correções diferenciais de pseudodistâncias, geradas por uma estação de referência através do protocolo de comunicação RTCM (Radio Technical Commission for Maritime Services). Provém alta precisão, podendo fornecer erros na escala de centímetros. 

Dentro do método diferencial existe ainda o sistema **RTK**. O sistema RTK (Posicionamento Cinemático em Tempo Real) é composto por uma base de coordenadas conhecidas, que através de um link de rádio envia informações (correções) para o receptor móvel (rover), que faz o processamento dos dados em
tempo real. 

# MONTAGEM

## Base
São necessários os componentes a seguir pra realizar a montagem da base da estação:

* GNSS RTK R4 - BASE(Nº de Série - 94443-33)
* Base nivelante
* Barra extensora (0.250m)
* Base TDL450H
* Tripé CRAIN
* Antena externa
* Tripé da antena externa
* Bateria

Primeiramente, montar o tripé CRAIN GPS base e acoplar a base nivelante. Em seguida utilizar a barra extensora de 0,25 acoplando-a à base. Após tal montagem, prenda o GPS BASE na ponta da extensora. **OBS: Nunca ligar o GPS BASE sem antes conectar a antena.** Encaixar a base TDL450H em uma das pernas do Tripé. Após a montagem completa, utilize a base niveladora para ajustar o GPS Base, mantendo-o sempre nivelado.

Em seguida, montar o tripé da antena do rádio e a haste de apoio da antena próximo ao GPS Base. Montar o conjunto de antenas do rádio externo e encaixa-lo na haste do tripé de rádio. É possível ajustar a altura da antena de rádio atravéz da haste de apoio a até 2.5m. Após a montagem, conecte a saída da antena ao rádio TDL450H. Com o cabo de 3 terminais (Lemo de 7 pinos, Lemo de 5 pinos e Adaptador Xt para baterias) Conecte a base TDL450 a porta 1 do GPS BASE. Com a base e antena conectadas, ligar a bateria no sistema. A antena do rádio deve ser montada no local mais alto possível, com o aumento de duas vezes da altura da antena, o sinal melhora em 40%.

Em alguns casos, apenas a bateria externa não será suficiente para o funcionamento correto do GPS, logo, deve-se utilizar a bateria do GPS BASE junto com a alimentação da bateria. 

## Rover

Componentes necessário:

* GNSS RTK R4 - ROVER (Nº de Série - 94443-36)
* Bastão de duas secções
* Antena de rádio interna
* Tripé para o rover, caso necessário
* Suporte para controladora

Primeiramente, conectar a antena de rádio ao GPS ROVER. Em seguida, encaixá-lo no bastão de duas secções. Caso preciso, utilizar o bipé do rover para mante-lo fixo em algum ponto. Após a montagem, conectar a bateria no GPS ROVER. **OBS: Nunca ligar o GPS ROVER sem antes conectar a antena.**

# CARACTERISTICAS GPS R4

## Painel Frontal

O GPS Trimble R4 possui um painel frontal com 3 LEDs que servem para a indicação de bateria, conexão de rádio e rastreamento de satélites. 

![image](https://user-images.githubusercontent.com/44469467/62215451-5d5a6580-b37d-11e9-9218-ca6c7e721844.png)

Além disso, ele possui apenas um botão. Pressione o botão para ligar, desligar ou realizar outras funções, como descrito abaixo:

![image](https://user-images.githubusercontent.com/44469467/62215253-f6d54780-b37c-11e9-8536-c3a0930d8b38.png)

** OBS: ** Ao manter pressionado o botão para desligar o GPS, o LED de satélites irá piscar indicando que se já se passou 2 segundos.

### LEDs

A tabela abaixo mostra os possíveis padrões dos LEDs para indicar o funcionamento do GPS:

![LEDs](https://user-images.githubusercontent.com/44469467/62215676-c2ae5680-b37d-11e9-88a5-6f52710049a8.png)

## Portas 

O GPS (Rover e Base) possuem duas portas de troca de dados na parte inferior. A porta 1 pose ser utilizada tanto para transferência de dados quanto para alimentar o GPS, já a porta 2 serve apenas para comunicação. 

![Portas](https://user-images.githubusercontent.com/44469467/62216408-17060600-b37f-11e9-9f51-97f42c8ce335.png)

Para mais informações sobre a função de cada pino, veja o manual do fabricante, Cápitulo 9: Cables and Connectors.

# ESPECIFICAÇÕES TÉCNICAS

Visando a a integração do Rover em uma plataforma robótica móvel, é importante considerar as seguintes características do GPS:

* Peso: 1.34 Kg
* Dimensões: 19.0 cm de diâmetro e 11.2 cm de altura (considerando conectores). Porém recomenda-se a utilização de alguma hasate para aumentar a altura total.
* Alimentação: 11 - 28 V DC na porta 1.
* Tempo de operação utilizando apenas bateria interna: O tempo de operação pode variar de 3.7 horas (3 horas e 40 minutos) a 5.8 horas (5 horas e 50 minutos). O tempo de duração vai depender diretamente do modo de operação do GPS, sendo o modo RTK o que mais consume e o modo apenas receptor o que menos consume.
* Temperatura de operação: -40ºC a 65ºC
* Resistência: Resistência a água e poeira IP67 com proteção a submerção temporária de até 1 metro na água.
* Output:  NMEA-0183: AVR; GGA; GSA; GST; GSV; PTNL,GGK; PTNL,GGK_SYNC; HDT; PTNL,PJK; PTNL,PJT; RMC, ROT; PTNL,VGK; VHD; VTG; ZDA; GSOF (Trimble Binary Streamed Output); RT17;   
* Comunicação: Duas portas seriais RS-232 com baudrate de até 115200. Normalmente utiliza-se 38400.
* Inicialização pode ser realizada em movimento ou não, tendo tempo de até 20s. 

# LEVANTAMENTO

## Métodos de Levantamento 

Após a estação estiver completamente montada, é possível realizar o levantamento da posição através da controladora. Para isso, ligue os dois GPS, pressionando os botões Além do método RTK, estão disponíveis os seguintes tipos de levantamento:

* RTK e Preenchiemento - Este tipo de levantamento permite continuar um levantamento cinemático quando um contato de rádio é perdido. Os dados de preenchimento devem ser pós-processados.

* RTK e Registro de dados - Este tipo de levantamento registra dados GNSS não processados durante um levantamento RTK.

*  FastStatic - Um levantamento FastStatic é um levantamento pós processado que usa ocupações de até 20 minutos para coletar dados GNSS brutos. Os dados são pós processados para obtenção de precisões abaixo do centímetro. Tipicamente, os tempos de ocupação variam com base no número de satélites. Requer-se no mínimo quatro satélites.

# Controladora



# CONFIGURAÇÃO DO GPS PARA ENTRADA NMEA

Para utilizar o GPS com ROS, é necessário configurar as portas do ROVER para que ele permita saída de mensagens do tipo NMEA. A configuração precisa ser realizada no aplicativo [GPS Configurator ](kb.unavco.org/kb/assets/331/GPSCfg-v3711.exe)  da Trimble (A versão 3.771 foi utilizada para a configuração).  **OBS: Conectar a antena no ROVER antes de conecta-lo ao computador ou colocar a bateria nele.**



Para conectar o ROVER no computador, basta utilizar uma de suas portas de dados (1 ou 2). É necessário utilizar um adaptador caso o computador utilizado não possua entrada para porta serial. Dentre vários adaptadores utilizados, o único que funcionou com os dispositivos TRIMBLE (GPS RTK e o GPS da trimble utilizado no Seekur Jr), foi o mostrado abaixo:

![Adaptador serial](https://user-images.githubusercontent.com/44469467/62157631-ffc60a80-b2e3-11e9-9745-b3615403b6c1.png)



Se você for configurar a porta 1 para saída NMEA, conecte o ROVER no computador pela porta 2. Caso for utilizar a porta 2 para saída NMEA, conecte-o através da porta 1.


![Conexões](https://user-images.githubusercontent.com/44469467/62157802-5f241a80-b2e4-11e9-8fd9-b4ba0db72711.png)




Após instalar o GPS Configurator, selecionar o dispositivo utilizado e a porta. Selecione a opção Trimble R8/R6/R4 e aperte em conectar 

![gpsconfig1](https://user-images.githubusercontent.com/44469467/62158022-e3769d80-b2e4-11e9-8fe8-c7bcfa15b1f7.png)

Em seguida, selecione a aba Serial outputs. Nesta aba é possível configurar quais tipos de mensagens, a frequência e a porta de saída. Para utilizar mensagens NMEA, selecione o botão "Add" na janela NMEA.

![gpsconfig2](https://user-images.githubusercontent.com/44469467/62158178-3fd9bd00-b2e5-11e9-86a8-579b5ef40c57.png)

Selecione ao tipo de mensagem, a frequência e a porta. As mensagens recomendadas são:

* GGA - Possui latitude, longitude e tipo de correção.  
* GST - Contém informações de erro.
* PJT - Tipo de projeção utilizada.

Porém outros tipos de mensagens também podem ser utilizadas.


![Configuração](https://user-images.githubusercontent.com/44469467/62158519-005fa080-b2e6-11e9-823e-dd50d4894bb5.png)

Na seção "Port settings" altere a opção "Parity" da porta a ser utiliza para "None". Após selecionar todas as mensagens desejadas, pressione "Aplicar" e em seguida "OK".