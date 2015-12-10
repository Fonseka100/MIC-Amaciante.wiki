# **Trabalho Final de Microcontroladores e Aplicações**
 
Alunos:  
Danilo Cardoso RA: 413437  
Tarcísio Fonseca Guidoni RA: 488941

**Introdução**  

Este trabalho consiste em um sistema que informa o momento correto para colocar o amaciante em uma máquina de lavar antiga, tendo como principal objetivo a praticidade e evitar o possível esquecimento ou atraso dessa operação.

**Problema**
Em máquinas de lavar roupas que são antigas, não há o dispenser para se colocar amaciante o que requer um constante monitoramento do tempo uma vez que este deve ser colocado durante o momento do enxágue. Se a pessoa perder este tempo suas roupas ficarão sem o amaciante pois a máquina já terá drenado toda a água para a centrifugação das mesmas.

**Solução**

Este projeto desenvolvido no laboratório de Microcontroladores e Aplicações traz uma solução para o problema supracitado. Sua instalação requer:

* barreira móvel a ser acoplada no botão rotacional da máquina de lavar 
* um LED na posição do enxágue ou no momento cujo amaciante deva ser colocado
* um sensor de luz na posição oposta ao LED com espaço para a passagem da barreira entre eles   

Quando o botão passa pela posição do enxágue, a qual chamaremos de crítica, a barreira bloqueia a luz oriunda do LED e faz com que haja uma diferença significativa lida pelo sensor de luz. Essa diferença é então interpretada pelo Arduino de modo a pausar o funcionamento da máquina e sinalizar que o amaciante deva ser colocado. Através de um botão o usuário pode voltar o funcionamento da mesma após ter colocado o amaciante.

**Componentes Utilizados**  
1 - Arduino Mega 2560  
1 - Fonte DC 5V  
1 - Motor de Passo
1 - Microcontrolador uln2003
1 - Grove - LCD RGB Backlight  
1 - Grove - Smart Relay  
1 - Grove - LED  
1 - Grove - Light Sensor  
1 - Grove - Base Shield  
1 - Grove - Buzzer  
1 - Grove - DIP LED Red-Red  

**Funcionamento do Projeto**  
Inicialmente quando a máquina for acionada, o motor de passo começará a girar, de acordo com a velocidade desejada, para representar o tempo em que a máquina funcionará antes de colocar o amaciante. Assim quando o motor de passo realizar uma ciclo completo,  ocorrerá uma interrupção pois o motor irá bloquear a passagem de luz para o sensor.  
Após o ciclo completo e com a interrupção, o motor de passo será desligado através do relay, e o LCD RGB BackLight irá apresentar uma mensagem indicando que é o momento de colocar o amaciante no dispenser e também uma buzina será acionada para alertar o usuário. Após o usuário colocar o amaciante, ele deve apertar um botão, para sinalizar que o procedimento foi feito, este botão irá gerar uma interrupção, que irá limpar a mensagem do LCD e o relé irá acionar novamente o motor.  
Este repositório apresentar também imagens e vídeos que ilustram o funcionamento do projeto além do código utilizado.
