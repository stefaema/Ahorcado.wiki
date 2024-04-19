## Quiero, Cómo, Para

1. Como jugador, quiero ver el título del juego ("Ahorcado") en la pantalla de carga para identificar el juego que estoy a punto de jugar.

2. Como jugador, quiero disfrutar de una animación de carga para tener una transición atractiva hacia la pantalla del Menú Principal y mantener mi interés.

3. Como jugador, quiero leer un contexto o historia breve en el Menú Principal para entender el escenario del juego y motivarme a jugar.

4. Como jugador, quiero un botón en el Menú Principal para poder empezar a jugar el juego.

5. Como acusante, quiero tener un campo de entrada de texto para poder proporcionar la palabra a adivinar antes de empezar el juego.

6. Como jugador, quiero un fondo estéticamente agradable en la pantalla del juego para crear una atmósfera atractiva.

7. Como jugador, quiero ver un personaje dibujado en la horca que represente mis vidas restantes para entender cuánto me queda antes de perder el juego.

8. Como jugador, quiero que el personaje en la horca cambie de estado según mis vidas restantes para tener una retroalimentación visual sobre mi progreso en el juego.

9. Como jugador, quiero un campo de entrada de texto y un botón de "adivinar" en la pantalla del juego para poder intentar adivinar la palabra secreta.

10. Como jugador, quiero que el juego reconozca si mi adivinanza es correcta o incorrecta y actúe en consecuencia (reducir vidas, actualizar la palabra secreta, etc.).

11. Como jugador, quiero ver una lista de letras que he probado previamente en la pantalla del juego para recordar qué letras ya he intentado.

12. Como jugador, quiero que el juego termine si pierdo todas mis vidas y tenga la opción de volver a jugar desde la pantalla de elección de palabra.

13. Como jugador, quiero que el juego termine si adivino la palabra secreta antes de perder todas mis vidas y tenga la opción de volver a jugar desde la pantalla de elección de palabra.



## Gherkin


Funcionalidad: Cartel del Juego y Jugabilidad

  Escenario: Mostrar Título del Juego en la Pantalla de Carga

    Dado que soy un jugador

    Cuando cargo el juego

    Entonces debería ver el título "Ahorcado" en la pantalla de carga


  Escenario: Disfrutar de la Animación de Carga para una Transición Suave al Menú Principal

    Dado que soy un jugador

    Cuando cargo el juego

    Entonces debería disfrutar de una animación de carga que transiciona a la pantalla del Menú Principal





  Escenario: Leer un Breve Contexto o Historia en el Menú Principal

    Dado que soy un jugador

    Cuando llego al Menú Principal

    Entonces debería poder leer un breve contexto o historia para entender el escenario del juego y motivarme a jugar


  Escenario: Empezar el Juego desde el Menú Principal

    Dado que soy un jugador

    Cuando llego al Menú Principal

    Entonces debería tener un botón para empezar a jugar el juego


  Escenario: Proporcionar Palabra a Adivinar mediante Entrada de Texto

    Dado que soy un adivinador

    Cuando inicio el juego

    Entonces debería tener un campo de entrada de texto para proporcionar la palabra a adivinar


  Escenario: Mostrar Fondo Estético en la Pantalla del Juego

    Dado que soy un jugador

    Cuando empiezo a jugar el juego

    Entonces debería ver un fondo estéticamente agradable en la pantalla del juego para crear una atmósfera atractiva


  Escenario: Mostrar Personaje en la Horca Representando Vidas Restantes

    Dado que soy un jugador

    Cuando empiezo a jugar el juego

    Entonces debería ver un personaje dibujado en la horca representando mis vidas restantes para entender cuánto me queda antes de perder el juego


  Escenario: Cambiar Estado del Personaje Según Vidas Restantes

    Dado que soy un jugador

    Cuando empiezo a jugar el juego

    Entonces debería ver que el personaje en la horca cambia de estado según mis vidas restantes para tener una retroalimentación visual sobre mi progreso en el juego


  Escenario: Proporcionar Entrada de Texto y Botón de "Adivinar" en la Pantalla del Juego

    Dado que soy un jugador

    Cuando empiezo a jugar el juego

    Entonces debería tener un campo de entrada de texto y un botón de "Adivinar" en la pantalla del juego para poder intentar adivinar la palabra secreta


  Escenario: Reconocer Adivinanza Correcta o Incorrecta y Actuar en Consecuencia

    Dado que soy un jugador

    Cuando adivino una palabra

    Entonces el juego debería reconocer si mi adivinanza es correcta o incorrecta y actuar en consecuencia (por ejemplo, reducir vidas, actualizar la palabra secreta, etc.)


  Escenario: Mostrar Lista de Letras Previas en la Pantalla del Juego

    Dado que soy un jugador

    Cuando empiezo a jugar el juego

    Entonces debería ver una lista de letras que he probado previamente en la pantalla del juego para recordar qué letras ya he intentado


  Escenario: Finalizar Juego si Pierdo Todas las Vidas y Opción de Jugar de Nuevo

    Dado que soy un jugador

    Cuando pierdo todas mis vidas

    Entonces el juego debería terminar y proporcionarme la opción de jugar de nuevo desde la pantalla de elección de palabra


  Escenario: Finalizar Juego si Adivino la Palabra Correctamente y Opción de Jugar de Nuevo

    Dado que soy un jugador

    Cuando adivino la palabra secreta correctamente

    Entonces el juego debería terminar y proporcionarme la opción de jugar de nuevo desde la pantalla de elección de palabra

