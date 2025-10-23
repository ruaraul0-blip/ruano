<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trivial Pedagógico</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuración de la fuente Inter -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fc; /* Fondo claro */
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }
        .trivia-container {
            max-width: 700px;
            width: 100%;
            background-color: #ffffff;
            border-radius: 1.5rem; /* Esquinas más redondeadas */
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
            padding: 3rem;
            transition: all 0.3s ease-in-out;
        }
        .answer-btn {
            @apply w-full py-3 px-4 mb-3 text-left font-semibold rounded-lg transition-all duration-200 shadow-md;
            background-color: #e0f2fe; /* Azul claro */
            color: #0c4a6e; /* Azul oscuro para el texto */
            border: 2px solid #a5f3fc;
        }
        .answer-btn:hover:not(.disabled) {
            background-color: #bae6fd; /* Un poco más oscuro al pasar el ratón */
            transform: translateY(-2px);
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }
        .answer-btn.correct {
            background-color: #6ee7b7; /* Verde suave */
            border-color: #34d399;
            color: #065f46;
        }
        .answer-btn.incorrect {
            background-color: #fca5a5; /* Rojo suave */
            border-color: #f87171;
            color: #991b1b;
        }
        /* Estilo para el botón de Reinicio/Siguiente */
        #next-btn {
            @apply mt-6 py-3 px-8 text-white font-bold rounded-full transition-all duration-300 shadow-lg;
            background-color: #0ea5e9; /* Azul principal */
        }
        #next-btn:hover {
            background-color: #0284c7; /* Azul más oscuro al pasar el ratón */
            transform: scale(1.05);
        }
        #score-display {
            color: #0ea5e9; /* Color de acento */
        }

        /* Responsive adjustments */
        @media (max-width: 640px) {
            .trivia-container {
                padding: 1.5rem;
                border-radius: 1rem;
            }
            .answer-btn {
                font-size: 0.9rem;
                padding: 0.75rem 1rem;
            }
        }
    </style>
</head>
<body>

<div class="trivia-container">
    <header class="text-center mb-8">
        <h1 class="text-3xl font-extrabold text-gray-800 border-b-4 border-blue-500 pb-2 inline-block">
            Trivial Pedagógico
        </h1>
    </header>

    <!-- Área de la Pregunta y Opciones -->
    <div id="game-area">
        <div id="question-card" class="bg-blue-50 p-6 rounded-xl mb-6 shadow-inner">
            <p id="question-number" class="text-sm font-medium text-blue-600 mb-2"></p>
            <h2 id="question-text" class="text-xl font-semibold text-gray-700">Cargando pregunta...</h2>
        </div>

        <div id="answer-buttons" class="grid gap-3 md:grid-cols-2">
            <!-- Los botones de respuesta se inyectarán aquí -->
        </div>

        <!-- Área de Retroalimentación Visual y Mensajes -->
        <div id="feedback-message" class="text-center mt-6 text-lg font-bold min-h-[1.5rem]"></div>
        <div id="visual-feedback" class="text-center mt-2 text-6xl min-h-[4rem]"></div>
    </div>

    <!-- Controles y Puntuación -->
    <footer class="mt-8 flex justify-between items-center">
        <div class="text-xl font-bold text-gray-600">
            Puntuación: <span id="score-display" class="text-blue-500">0</span>
        </div>
        <button id="next-btn" class="hidden">Siguiente Pregunta</button>
    </footer>

    <!-- Modal de Fin de Juego -->
    <div id="result-modal" class="fixed inset-0 bg-gray-900 bg-opacity-70 flex justify-center items-center p-4 hidden z-50">
        <div class="bg-white p-8 rounded-xl shadow-2xl text-center max-w-sm w-full">
            <svg class="w-16 h-16 mx-auto text-blue-500 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
            <h3 class="text-2xl font-bold text-gray-800 mb-3">¡Juego Terminado!</h3>
            <p class="text-lg text-gray-600 mb-6">Tu puntuación final es:</p>
            <p id="final-score" class="text-4xl font-extrabold text-blue-600 mb-8">0/0</p>
            <button onclick="startGame()" class="w-full py-3 bg-green-500 hover:bg-green-600 text-white font-bold rounded-full transition duration-300">
                Jugar de Nuevo
            </button>
        </div>
    </div>
</div>

<script>
    // Definición de las preguntas, respuestas y la respuesta correcta.
    // La respuesta correcta SIEMPRE debe ser el primer elemento del array 'options'
    const questions = [
        {
            question: "¿Cuál es la disciplina pedagógica que se encarga de estudiar y aplicar los métodos, técnicas y estrategias más adecuadas para optimizar la enseñanza y el aprendizaje?",
            options: ["Didáctica", "Pedagogía", "Psicología", "Magisterio"]
        },
        {
            question: "¿Qué disciplina es el estudio de cómo pensamos, sentimos y actuamos, actuando como una 'lupa' para entender el funcionamiento de nuestra mente?",
            options: ["Psicología", "Pedagogía", "Intervención Educativa", "Modelo Humanista"]
        },
        {
            question: "¿Cuál es el arte y la ciencia de enseñar, que se centra en cómo ayudar a las personas a aprender mejor según su edad y entorno?",
            options: ["Pedagogía", "Didáctica", "Magisterio", "Educare"]
        },
        {
            question: "¿Qué Modelo Docente ayuda a los alumnos a pensar sobre los problemas de la sociedad, queriendo que se den cuenta y aprendan a cambiarlos?",
            options: ["Modelo Sociocrítico", "Modelo Cognitivista", "Modelo Conductista", "Modelo Académicista"]
        },
        {
            question: "¿Qué Modelo Docente se caracteriza por su empatía, creando un ambiente de respeto y escucha activa para fomentar el desarrollo integral de cada estudiante?",
            options: ["Modelo Humanista", "Modelo Sociocrítico", "Modelo Tradicional", "Modelo Conductista"]
        },
        {
            question: "¿Qué Modelo Docente se enfoca en cómo aprendes, interesándose por lo que pasa dentro de tu cabeza como la forma en que entiendes, recuerdas y resuelves problemas?",
            options: ["Modelo Cognitivista", "Modelo Conductista", "Modelo Humanista", "Modelo Académicista"]
        },
        {
            question: "¿Qué concepto describe la enseñanza donde el profesor tiene todo el conocimiento y el alumno solo escucha, aprende y repite, siendo el profesor el protagonista?",
            options: ["Educare", "Educere", "Intervención Educativa", "Educación Informal"]
        },
        {
            question: "¿Qué concepto se basa en que el profesor no da todas las respuestas, sino que te hace pensar y te anima a descubrir cosas por ti mismo (ej. '¿Qué pasaría si...?')?",
            options: ["Educere", "Educare", "Magisterio", "Educación Formal"]
        },
        {
            question: "El refuerzo escolar para mejorar el rendimiento académico y los talleres de técnicas de estudio son ejemplos de:",
            options: ["Intervención Educativa", "Intervención Socioeducativa", "Educación Informal", "Educación No Formal"]
        },
        {
            question: "Los talleres de resolución de conflictos para mejorar la convivencia y las actividades de inclusión social se aplican en contextos comunitarios. Esto es un ejemplo de:",
            options: ["Intervención Socioeducativa", "Intervención Educativa", "Educación Formal", "Modelo Conductista"]
        },
        {
            question: "¿Qué tipo de educación es un sistema institucionalizado, jerárquico y con certificación oficial (como primaria o universidad)?",
            options: ["Educación Formal", "Educación No Formal", "Educación Informal", "Magisterio"]
        },
        {
            question: "¿Cuál de las siguientes es considerada una Competencia Personal de un educador según la información proporcionada?",
            options: ["Trato afectuoso", "Programación de actividades", "Evaluación", "Conocimiento de la normativa"]
        },
        // --- PREGUNTAS ADICIONALES ---
        {
            question: "¿Cuál es la profesión o los estudios universitarios que preparan a alguien para ser maestro/a, especialmente en educación infantil y primaria?",
            options: ["Magisterio", "Pedagogía", "Didáctica", "Psicología"]
        },
        {
            question: "¿Qué Modelo Docente utiliza la repetición y se enfoca en lo que el alumno hace, usando el castigo académico como una forma de buscar el mejor rendimiento?",
            options: ["Modelo Conductista", "Modelo Humanista", "Modelo Sociocrítico", "Modelo Cognitivista"]
        },
        {
            question: "¿Qué Modelo Docente se caracteriza porque el profesor habla, el alumno escucha, y el conocimiento se considera que está en los libros y el docente lo sabe todo?",
            options: ["Modelo Académicista / Tradicional", "Modelo Sociocrítico", "Modelo Humanista", "Modelo Cognitivista"]
        },
        {
            question: "Un taller de idiomas o un curso de habilidades específicas, sin certificación oficial institucionalizada, corresponde a la:",
            options: ["Educación No Formal", "Educación Formal", "Educación Informal", "Intervención Educativa"]
        },
        {
            question: "¿Cuál de las siguientes etapas de la 1ª infancia (0-6 años) es no gratuita y voluntaria?",
            options: ["Primer ciclo (0-3 años)", "Segundo ciclo (3-6 años)", "La 2ª infancia (6-12 años)", "La educación formal obligatoria"]
        },
        {
            question: "¿Cómo se denomina el desarrollo infantil cuando el niño crece y se desarrolla de igual manera en lo físico, mental y emocional, sin que un área se quede atrás?",
            options: ["Crecimiento en Armonía", "Desarrollo Integral", "Descubrimiento y Exploración del Entorno", "Comunicación y Representación de la Realidad"]
        },
        {
            question: "¿Qué competencia profesional del educador se refiere a la necesidad de no improvisar las clases, usar la creatividad y poder adaptar las actividades a la clase?",
            options: ["Programación de actividades", "Evaluación", "Conocimiento y aplicación de la normativa", "Manejo de entrevistas y reuniones"]
        },
        {
            question: "¿Cuál es la competencia social que implica ser asertivo y resiliente para relacionarse con los demás, incluidos alumnos, profesores o familias?",
            options: ["Habilidades sociales", "Capacidad de empatía", "Habilidad para la resolución de conflictos", "Trato afectuoso"]
        }
    ];
    
    // --- NUEVOS ARRAYS DE FEEDBACK GRACIOSO ---
    const successFeedback = [
        { emoji: '🤩', message: '¡Nivel de sabiduría: 100%! ¡Acertaste!' },
        { emoji: '👑', message: '¡Eres el rey/reina de la Pedagogía! Correcto.' },
        { emoji: '✅🥳', message: '¡Felicidades, la respuesta es correcta! Digno de aplauso.' },
        { emoji: '🤯', message: '¡Tu cerebro está en modo turbo! Respuesta perfecta.' },
        { emoji: '💯', message: '¡Puntuación perfecta! No se puede discutir.' }
    ];

    const failureFeedback = [
        { emoji: '😵‍💫', message: '¡Oops! Eso no era, pero no pasa nada. ¡A seguir intentándolo!' },
        { emoji: '🫠', message: '¡Error 404: Conocimiento no encontrado! La correcta estaba resaltada.' },
        { emoji: '😭', message: '¡Tristeza! Pero recuerda, de los errores se aprende. ¡Siguiente!' },
        { emoji: '🛑', message: '¡Alto ahí! Respuesta incorrecta. Vuelve a revisar ese concepto.' },
        { emoji: '🥴', message: '¡No era esa! Pero mira el lado bueno: ahora sabes la respuesta correcta.' }
    ];

    let currentQuestionIndex = 0;
    let score = 0;
    let shuffledQuestions = [];

    // Elementos del DOM
    const questionText = document.getElementById('question-text');
    const questionNumber = document.getElementById('question-number');
    const answerButtons = document.getElementById('answer-buttons');
    const scoreDisplay = document.getElementById('score-display');
    const nextButton = document.getElementById('next-btn');
    const feedbackMessage = document.getElementById('feedback-message');
    const visualFeedback = document.getElementById('visual-feedback'); // Nuevo elemento
    const resultModal = document.getElementById('result-modal');
    const finalScore = document.getElementById('final-score');

    /**
     * Función auxiliar para mezclar un array (Algoritmo de Fisher-Yates).
     */
    function shuffleArray(array) {
        for (let i = array.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [array[i], array[j]] = [array[j], array[i]];
        }
        return array;
    }

    /**
     * Inicia o reinicia el juego.
     */
    function startGame() {
        currentQuestionIndex = 0;
        score = 0;
        scoreDisplay.textContent = score;
        resultModal.classList.add('hidden');
        nextButton.classList.add('hidden');
        feedbackMessage.textContent = '';
        visualFeedback.textContent = ''; // Limpiar retroalimentación visual

        // Mezcla las preguntas al inicio de cada juego
        shuffledQuestions = shuffleArray([...questions]);
        showQuestion();
    }

    /**
     * Muestra la pregunta y las opciones actuales.
     */
    function showQuestion() {
        resetState();
        const currentQuestion = shuffledQuestions[currentQuestionIndex];
        const questionNum = currentQuestionIndex + 1;
        questionNumber.textContent = `Pregunta ${questionNum} de ${shuffledQuestions.length}`;
        questionText.textContent = currentQuestion.question;

        // **Asegura que las respuestas se mezclen en cada pregunta.**
        const shuffledOptions = shuffleArray([...currentQuestion.options]);

        shuffledOptions.forEach(option => {
            const button = document.createElement('button');
            button.textContent = option;
            button.classList.add('answer-btn');
            // Almacenar si la opción es la correcta (que siempre es el primer elemento de currentQuestion.options)
            if (option === currentQuestion.options[0]) {
                button.dataset.isCorrect = 'true';
            }
            button.addEventListener('click', () => checkAnswer(button));
            answerButtons.appendChild(button);
        });
    }

    /**
     * Restablece el estado de los botones (elimina los botones anteriores).
     */
    function resetState() {
        while (answerButtons.firstChild) {
            answerButtons.removeChild(answerButtons.firstChild);
        }
        nextButton.classList.add('hidden');
        feedbackMessage.textContent = '';
        visualFeedback.textContent = ''; // Limpiar retroalimentación visual
    }

    /**
     * Verifica la respuesta seleccionada por el usuario.
     */
    function checkAnswer(selectedButton) {
        const isCorrect = selectedButton.dataset.isCorrect === 'true';

        // Deshabilita todos los botones para evitar múltiples clics
        Array.from(answerButtons.children).forEach(button => {
            button.classList.add('disabled');
            button.removeEventListener('click', checkAnswer);
            // Muestra cuál era la respuesta correcta
            if (button.dataset.isCorrect === 'true') {
                button.classList.add('correct');
            } else {
                button.classList.add('incorrect');
            }
        });

        if (isCorrect) {
            score++;
            scoreDisplay.textContent = score;
            selectedButton.classList.remove('incorrect'); // Asegurar que solo tenga el color correcto
            
            // --- Feedback aleatorio para acierto ---
            const feedback = successFeedback[Math.floor(Math.random() * successFeedback.length)];
            feedbackMessage.textContent = feedback.message;
            feedbackMessage.classList.remove('text-red-600');
            feedbackMessage.classList.add('text-green-600');
            visualFeedback.textContent = feedback.emoji; // Mostrar emoji de "meme"
            
        } else {
            selectedButton.classList.remove('correct'); // Asegurar que solo tenga el color incorrecto
            
            // --- Feedback aleatorio para fallo ---
            const feedback = failureFeedback[Math.floor(Math.random() * failureFeedback.length)];
            feedbackMessage.textContent = feedback.message;
            feedbackMessage.classList.remove('text-green-600');
            feedbackMessage.classList.add('text-red-600');
            visualFeedback.textContent = feedback.emoji; // Mostrar emoji de "meme"
        }

        nextButton.textContent = 'Siguiente Pregunta';
        nextButton.classList.remove('hidden');
    }

    /**
     * Avanza a la siguiente pregunta o termina el juego.
     */
    function handleNextButton() {
        currentQuestionIndex++;
        if (currentQuestionIndex < shuffledQuestions.length) {
            showQuestion();
        } else {
            endGame();
        }
    }

    /**
     * Muestra el modal de fin de juego.
     */
    function endGame() {
        finalScore.textContent = `${score} de ${shuffledQuestions.length}`;
        resultModal.classList.remove('hidden');
        document.getElementById('game-area').style.display = 'none';
        nextButton.classList.add('hidden');
    }

    // Inicialización
    document.addEventListener('DOMContentLoaded', () => {
        // Enlazar el evento al botón de Siguiente/Reiniciar
        nextButton.addEventListener('click', handleNextButton);
        document.getElementById('game-area').style.display = 'block';
        startGame();
    });

</script>
</body>
</html>
