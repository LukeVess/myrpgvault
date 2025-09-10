---
map_height_y: 12800
map_width_x: 12800
scale_pixels: 268
scale_pixels_range: 25
mapCalc1: 0.09328358208955223
---

> [!NOTE]- Quick Calculator  
> Map Height in Pixels: `INPUT[number:map_height_y]`  
> Map Width in Pixels: `INPUT[number:map_width_x]`  
> lat: `VIEW[{map_height_y} / 2][math]`  
> long: `VIEW[{map_width_x} / 2][math]`  
> How Many Pixels In Scale: `INPUT[number:scale_pixels]`  
> How Many Units in Scale: `INPUT[number:scale_pixels_range]`  
> Scale: `VIEW[1/({scale_pixels}/{scale_pixels_range})][math:mapCalc1]`



```leaflet  
id: cityparahelm ### Must be unique with no spaces  
image: [[teste 123-min.png]] ### Link to the map image file. Do not add a ! in front of the image  

bounds: [[0,0], [12800, 12800]] ### Size of the map in px Height_y, Width_x. Ignore 0,0  
height: 850px ### Size of the leaflet embed in px on your screen  
width: 95% ### Size of the leaflet embed in your note  
lat: 6400 ### To center the map, make this half of the map height.  
long: 6400 ### To center the map, make this half of the map width.  
minZoom: -6 ### Controls how far away from the map you can zoom out. Hover over the target icon to see the current level.  
maxZoom: 1 ### Controls how far towards the map you can zoom in. Hover over the target icon to see the current level.  
defaultZoom: -1 ### Sets the default zoom level when the map loads. Hover over the target icon to see the current level.  
zoomDelta: 0.5 ### Adjust how much the zoom changes when you zoom in or out.  
unit: mi ### The value displayed when measuring so you know what type of unit is being measure.  
scale: 0.09328358208955223 ### Real units/px (resolution) of your map  
recenter: false  
darkmode: true ### marker

```
^mymapblock



### O-Laboratório


### O-laboratório(subsolo)
A passagem secreta chega até um sublevel secreto. O ambiente é escuro a um primeiro momento, o ar é húmido e o ambiente é consideravelmente frio. O ambiente é cheio de diferentes quinquilharias e projetos inacabados. Ao centro, é possível visualizar o local onde possivelmente era montado os canhões. Ao oeste, uma pesquisa nova do irmão, ao oeste, uma considerável grande biblioteca. Ao norte, a sua mesa de pesquisa. É possível ver manchas de sangue no chão. 

###### O deque no norte
Ao norte é perceptível o deque central misterioso. Ele possui 10 telas (espelhos) milimetricamente colocados e em cada um, é possível ver que possui imagens da vila. Estas imagens estão girando por algum motivo. 

Abaixo deles, em uma mesa de madeira, é possível visualizar 10 válvulas de ferro, cada um com um respectivo botão de mesmo material. 

Ao lado, uma cúpula de vidro quebrada mostra revela uma chave posta em uma fechadura, aparentemente às pressas. 

----
As telas são como se fossem câmeras de segurança, que passam por um projeto de refração de espelhos feitos pelo engenheiro gnomo. As válvulas servem para girar manualmente os canhões, e os botões, consequentemente, servem para ativar. É muito pesado e consideravelmente demorado. Caso o grupo retire a chave da cúpula, os canhões ficam estáticos e todos apontam para a cada da herbalista.

Este é o sistema manual de defesa da cidade, algo que deveria ocorrer caso o distintivo do sherife falhasse por algum motivo. Por isso ele é mais rudimentar e mais pesado. Aqui, seria o local onde o Sherife viria para poder usar seu distintivo que serve como controle remoto para visualizar individualmente a vista de cada canhão e os atirar com total precisão. 

###### O leste
Ao leste, é possível notar a biblioteca do anão com seus mais grandiosos projetos. Esta parte está parcialmente queimada.

Investigando, é possível encontrar alguns projetos menores deixados para trás, entre eles, um projeto de um balão de ar quente, o sistema que o gnomo fez de maneira hidraulica com os moinhos de água e o por que que a vila foi construida em formato circular. 

É possível ver que o gnomo estava também estudando como criar algum automato que funcionasse de maneira consciente e que tivesse livre arbítrio. 

###### O projeto inacabado
Ao oeste é possível visualizar uma enguia elétrica gigante conectada a cabos à uma espécime de voltímetro. É um projeto do gnomo para tentar conseguir eletricidade de forma alternativa à construção de moinhos. 

Ela oferece problemas ao grupo apenas se eles quiserem mata-la. 

Caso alguém do grupo consiga se comunicar com ela, ela explica o que viu e o que aconteceu. Os capangas invadiram o laboratório e descobriram a passagem secreta. O Sherife teve que usar o sistema manual pois seu distintivo estava falhando e não saía de seu peito de forma alguma. Quando invadiram, atiraram no Sherife para acertar apenas sua pistola, e o mesmo não teve coragem de matar seu próprio irmão. Eles levaram um projeto, uma pedra estranha e atearam fogo em tudo.

###### O Centro 
Ao centro, é possível ver uma espécime de palco, onde ele cria suas engenharias e estuda constantemente. Agora vazio, o grupo pode supor que ele estivesse em processo final de finalizar a blueprint do seu último projeot.

###### A arquibancada
Na arquibancada dele, é possível ver ferramentas, engrenagens e coisas do tipo. Caído, no chão abaixo da arquibancada, possui uma página do que ele estaria tentando criar. Algo como se fosse a própria capa do projeto, agora roubado. "O Canhão da Aurora."

### A-Feira-Central
A Feira central é tomada por comeciantes locais que vem cá vender suas especiárias. 

Eles podem falar de uma viajante estranha que veio a mais ou menos 1 mês, que vendia especiarías e que tentou se comunicar várias vezes com o gnomo sem sucesso. Podem dizer que ela falou com o próprio aprendiz, antes de partir. 

### Blackfire-Blacksmith
O Ferreiro Broom Blacksmith é sério, e nega qualquer tipo de comunicação inicial com os aventureiros. Ele era o mão esquerda do Ezekiel, produzindo sempre peças sob medida de forma anônima. Só ele, o gnomo aprendiz e o próprio Ezekiel sabiam da passagem secreta do laboratório. Ele diz aos aventureiros que o rosto de um deles é familiar ao de um dos que ateou fogo e atacou a cidade, parecido muito com o líder. 

A sua filha Tyla, por outro lado, é muito simpática. Uma jovem de 12 anos que ajuda e fala bastante com o grupo. 

### Poor-Bitch
A Puta pobre é a estalagem onde fica Reltih, um ex médico que ajudou o gnomo no passado com suas fortes dores na perna, hoje, um estalajeiro. Ele trata os aventureiros como família e fornece comida e estalagem de graça por estarem ajudando o gnomo que tanto lhe ajudou.

A estalagem é modesta, serve constantemente a mesma bebida alcóolica à base de batatas e não tem muitos viajantes nela a não ser os próprios locais que vão para fazer seu happy hour. O estalajeiro conhece apenas sobre o laboratório e onde o gnomo está, não viu muito do ataque. 
### The-bandend
Na terceira noite, um homem virá para a cidade encapuzado e dará cabo do último sobrevivente
### Erdgar-Goods

### The-Ore-Smith
### Cindermoss-Herbalist
### Construtor-Efervercente
Caso o grupo consiga maior empatia com o padre João Figueiredo, ele pode quebrar parte de seu sigilo clerical e falar ao grupo o por que acha que o Gnomo Ezekiel está amaldiçoado por deus. 

Segundo ele, o Ezekiel se confessou, com medo de ter criado uma arma potente demais. Ele estava estudando os efeitos de uma pedra misteriosa e descobriu uma forte fonte de eletricidade nela, e está agora tentando criar uma arma capaz de canalizar essa pedra e fazer o canhão mais forte de todos. 
### Casa-do-Aprendiz

### Casa-do-Irrek
Caçador recluso da socidade, Irrek odeia companhia de humanos. Ele tem um Furão de estimação e o grupo tratar bem o furão, ele fala para o grupo onde o aprendiz está. 

Ele também pode falar que sabe de onde eles vieram, e se for contratado, ele pode fazer o rastreamento de onde está o acampamento deles. 

### Random-Characters
 Mareras the Glassworker 
• Gil the Bald, Brewmaster 
• Niel the Miller 
• Will-O-Scein, Apprentice Leatherworker 
• Hael the Crane, Master Smith 
• Ansich, Baker 
• Chatham the Quiet, Bone and Antler worker 
• Oyd Tallson, Carpenter 
• Moeroj the Tanner

### The-forest
Na floresta, o Gnomo estará magro, destrunido com o tempo e completamente machucado. Ele informa ao grupo o que aconteceu se prometerem deixar ele vivo, não matarem ele e matarem aqueles que o fizeram mudar de ideia. 
### The-Cave

### The-Camp


### NPCs
Althra Cindermoss (Herborista da Vila)
- Cuida do Sherife com unguentos e poções.
    
- Alega que a doença não é só física, mas também mágica.
    
- Pode orientar os jogadores a buscar ingredientes raros para um antídoto temporário.


Jorna Erdgar (dona da loja Erdgar Goods)
- Comerciante falante, sabe de todos os rumores.
    
- Viu estranhos mercadores entregando caixas metálicas (munição mágica) aos pistoleiros.
    
- Pode vender suprimentos, mas cobra caro.

Ferreiro Brom e sua filha Tyla
- - Brom é sério, só trabalha com aço tradicional.
        
    - Tyla é curiosa e admira o trabalho de artífices, pode ajudar os heróis com consertos improvisados.

Kerrik, o Caçador Local
- Durão e solitário.
    
- Viu os irmãos preparando o ataque na floresta antes da emboscada.
    
- Não confia em ninguém, mas respeita força e coragem

**Mercador Estranho (Agente do Ser Maligno)**

- Vendedor ambulante que trouxe pólvora e munições rúnicas para a gangue.
    
- Já terá deixado a vila quando os heróis chegarem, mas NPCs podem ter visto ele.
    
- Talvez volte em futuras sessões como antagonista mascarado.

**O Aprendiz Perdido do Sherife (gnomo jovem)**
Fellen Flukefield
- Era aprendiz de artífice.
    
- Sabe um pouco sobre o _Canhão da Aurora_, mas fugiu durante o ataque.
    
- Está escondido na floresta com medo de ser acusado de traição.

### Statblocks

### Progressão da Doença
1. **Primeiros Dias (1–3 dias após o ataque)**
    - O xerife está fraco, febril, parece que pegou uma “doença comum”.
    - Ele ainda consegue dar ordens e até mexer um pouco nos mecanismos da vila, mas cada esforço o faz tossir sangue.
        
2. **Estágio Médio (4–7 dias)**
    
    - A runa já drenou parte significativa da alma.
    - Ele começa a ter lapsos de memória, fala coisas desconexas e perde coordenação.
    - O corpo fica pálido, as veias ficam levemente azuladas como se brilhassem sob a pele.
    - A vila já não pode mais contar com sua ajuda prática.
    
3. **Estágio Crítico (8–10 dias)**
    
    - Quase imóvel, preso na cama.
    - Os olhos já não abrem facilmente e ele respira com esforço.
    - Metade da alma dele já está na pedra.
    - Se alguém usar magia de detecção, perceberá uma “corda rúnica” invisível ligando o corpo dele a algum ponto externo (a gema).
        
4. **Colapso (11–12 dias)**
    
    - A alma é totalmente sugada.
    - O xerife morre fisicamente e o que sobra é um corpo frágil, sem vitalidade.
    - A pedra de alma se completa, ficando pronta para ser usada na criação do golem.

`clock 7 / 12`


