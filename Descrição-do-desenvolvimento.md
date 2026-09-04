# Descrição de Desenvolvimento do Jogo
Começamos a planeja-lo durante as aulas de Programação para Dispositivos Móveis, e programando a base de tudo, e só depois disso, após ter consolidado a base do jogo, discutimos tudo para a aplicação definitiva, e então começamos a adicionar mecânicas ao jogo. E então fomos "esculpindo" o jogo, para que ele ficasse com o designe e a jogabilidade que desejávamos.

# Cenas do Jogo
## Menu inicial
<img width="1592" height="895" alt="Captura de tela 2026-09-03 214959" src="https://github.com/user-attachments/assets/b20abd6e-78a7-4958-8c14-d9eeb9357d17" />
Na parte superior central temos o título "AVENTURAS DE ABELHA",  em letras grandes, pretas e em negrito. Logo abaixo estão três botões principais:

- Jogar: inicia a partida;
- Sair: encerra ou retorna da aplicação;
- Créditos: apresenta os desenvolvedores do jogo.

No lado direito da tela tem uma imagem relacionada ao filme "Querida, Encolhi as Crianças", que é um elemento visual complementar da interface.

## O jogo
<img width="1593" height="896" alt="Captura de tela 2026-09-03 215421" src="https://github.com/user-attachments/assets/12e2677f-f79e-47e0-ba2a-6fadf69887c8" />
A cena principal do jogo adapta o momento em que as crianças, após serem encolhidas, utilizam uma abelha para atravessar o enorme jardim. na adaptação, o jogador assume o controle da abelha e deve realizar o percurso enquanto desvia dos elementos do cenário. A abelha possui movimento automático para frente, fazendo com que o jogador se preocupe principalmente com sua direção. o jogador poderá movimentá-la para cima, baixo, esquerda e direita utilizando as teclas W, S, A e D. O jardim será construído para representar a diferença de escala causada pelo encolhimento das crianças, fazendo com que elementos comuns, como folhas, flores, galhos, pedras e outros objetos, funcionem como grandes obstáculos durante o voo. Durante o percurso, a abelha deverá evitar os obstáculos para chegar ao final da fase. Caso colida com um obstáculo, o jogador perderá uma vida e poderá retornar ao início ou ao último ponto de controle. O jogador começará com 3 vidas. ao perder todas elas, a partida será encerrada e a cena de créditos será exibida. após os créditos, o jogador retornará ao menu inicial, podendo iniciar uma nova partida.


## Game over
<img width="1593" height="898" alt="Captura de tela 2026-09-03 215437" src="https://github.com/user-attachments/assets/0fda87c8-5843-40cd-a317-22855a8460f5" />
A imagem tem um fundo branco e, na região superior, o texto "GAME OVER", utilizando uma fonte grande, preta e em negrito. Abaixo do título temos um único botão chamado "Reiniciar", que permite ao jogador iniciar novamente a partida. O botão segue o mesmo padrão visual do menu principal, utilizando fundo vermelho, texto branco, tamanho grande e cantos arredondados.

# Conceitos
## Teclado
O teclado será utilizado como principal forma de interação durante a cena jogável. As teclas W, A, S e D serão responsáveis por controlar a movimentação da abelha, permitindo que o jogador a mova para cima, baixo, esquerda e direita. A abelha permanecerá avançando no percurso de forma simulada, enquanto os obstáculos serão movimentados em sua direção, criando a sensação de que ela está voando pelo cenário.

## Colisões
As colisões serão utilizadas para identificar quando a abelha entrar em contato com os obstáculos que se aproximam durante o percurso. Quando uma colisão ocorrer, o jogador perderá uma vida. Os obstáculos e a abelha possuirão componentes de colisão para que a Unity consiga identificar esses contatos. Ao perder todas as vidas, a partida será encerrada e o jogador será direcionado para a cena de créditos.

## Física
O sistema de física da Unity será utilizado para controlar o comportamento da abelha e dos elementos do cenário. A abelha poderá utilizar um Rigidbody para controlar sua movimentação e permitir que suas interações físicas sejam reconhecidas pela Unity. Os obstáculos também poderão utilizar componentes físicos para realizar seu movimento em direção à abelha e interagir com ela através das colisões.

## Junções
As junções serão utilizadas para conectar as asas da abelha ao seu corpo. As asas serão objetos separados ligados ao corpo através de uma junção, permitindo que realizem um movimento de rotação para simular o bater das asas durante o voo.

## Raycast
O Raycast será utilizado para verificar a posição da abelha em relação aos limites da área de voo. Um raio poderá ser projetado para baixo e para cima a partir da abelha, permitindo detectar a proximidade do chão ou de outros limites do cenário. Essas informações poderão ser utilizadas para impedir que o jogador saia da área jogável ou ultrapasse determinadas alturas durante o voo. Dessa forma, o Raycast terá uma função de controle do espaço de movimentação da abelha, enquanto as colisões serão responsáveis por detectar o contato com os obstáculos.

## Iluminação
A iluminação será utilizada para representar o ambiente do jardim e contribuir para a percepção de profundidade e escala do cenário. Será utilizada uma fonte de luz principal para representar a iluminação natural do ambiente, além das sombras produzidas pelos elementos presentes no jardim. A iluminação também ajudará a destacar a diferença de escala entre a abelha e os elementos do cenário, reforçando a ideia de que o jogador está atravessando um jardim em uma escala muito maior.

## Orientação a Objetos
A orientação a objetos será utilizada na organização dos scripts e dos diferentes elementos do jogo. Cada classe terá responsabilidades específicas, facilitando a organização e manutenção do projeto.











