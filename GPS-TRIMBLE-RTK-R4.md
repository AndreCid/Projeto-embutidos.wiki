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

## MONTAGEM

# Base
São necessários os componentes a seguir pra realizar a montagem da base da estação:

* GNSS RTK R4 - BASE(Nº de Série - )
* Base nivelante
* Barra extensora (0.250m)
* Base TDL450H
* Tripé CRAN
* Antena externa
* Tripé da antena externa
* Bateria

Primeiramente, montar o tripé do GPS base e acoplar a base nivelante. Em seguida utilizar a barra extensora. Em seguida montar o GPS BASE no sistema. **OBS: Nunca ligar o GPS BASE sem antes conectar a antena).** No tripé, encaixar a base TDL450H. 

Em seguida, montar o tripé da antena do rádio, conectando sua saída na base TDL450H. Conectar a base TDL450 a porta 1 GPS BASE. Com a base e antena conectadas, ligar a bateria no sistema. A antena do rádio deve ser montada no local mais alto possível, com o aumento de duas vezes a altura da antena, o sinal melhora em 40%.

Em alguns casos, apenas a bateria externa não será suficiente para o funcionamento correto da do GPS, logo, pode-se utilizar a bateria do GPS BASE junto com a alimentação da bateria. 

# Rover

Componentes necessário:

* GNSS RTK R4 - ROVER (Nº de Série - 94443-36)
* Bastão de duas secções
* Antena de rádio interna
* Tripé para o rover, caso necessário
* Suporte para controladora

Primeiramente, conectar a antena de rádio ao GPS ROVER. Em seguida, encaixá-lo no bastão de duas secções. Caso preciso, utilizar o tripé do rover para mante-lo fixo em algum ponto. Após a montagem, conectar a bateria no GPS ROVER. **OBS: Nunca ligar o GPS ROVER sem antes conectar a antena).**

## LEVANTAMENTO

Após a estação estiver completamente montada, é possível realizar o levantamento da posição através da controladora. Além do método RTK, estão disponíveis os seguintes tipos de levantamento:

* RTK e Preenchiemento - Este tipo de levantamento permite continuar um levantamento cinemático quando um contato de rádio é perdido. Os dados de preenchimento devem ser pós-processados.

* RTK e Registro de dados - Este tipo de levantamento registra dados GNSS não processados durante um levantamento RTK.

*  FastStatic - Um levantamento FastStatic é um levantamento pós processado que usa ocupações de até 20 minutos para coletar dados GNSS brutos. Os dados são pós processados para obtenção de precisões abaixo do centímetro. Tipicamente, os tempos de ocupação variam com base no número de satélites. Requer-se no mínimo quatro satélites.


## CONFIGURAÇÃO DO GPS PARA ENTRADA NMEA

Para utilizar o GPS com ROS, é necessário configurar as portas do ROVER para que ele permita saída de mensagens do tipo NMEA. A configuração precisa ser realizada no aplicativo [GPS Configurator ](kb.unavco.org/kb/assets/331/GPSCfg-v3711.exe)  da Trimble (A versão 3.771 foi utilizada para a configuração).  **OBS: Conectar a antena no ROVER antes de conecta-lo ao computador ou colocar a bateria nele.**

Para conectar o ROVER no computador, basta utilizar uma de suas portas de dados (1 ou 2). É necessário utilizar um adaptador caso o computador utilizado não possua entrada para porta serial. Dentre vários adaptadores utilizados, o único que funcionou com os dispositivos TRIMBLE (GPS RTK e o GPS da trimble utilizado no Seekur Jr), foi o mostrado abaixo:
![Adaptador USB-Serial](https://user-images.githubusercontent.com/44469467/61981063-f03a7f00-afce-11e9-853c-19b63cf17ffa.png)



 ![Conexões no ROVER](https://user-images.githubusercontent.com/44469467/61979328-ea8e6a80-afc9-11e9-8a49-ee21573e2976.png)
 
Se você for configurar a porta 1 para saída NMEA, conecte o ROVER no computador pela porta 2. Caso for utilizar a porta 2 para saída NMEA, conecte-o através da porta 1.



Após instalar o GPS Configurator, selecionar o dispositivo utilizado


