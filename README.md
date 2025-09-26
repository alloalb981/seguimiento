<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registro de Salidas al Baño</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f2f5;
        }
        .form-select, .form-input, .form-textarea {
            transition: all 0.2s ease-in-out;
        }
        .form-select:focus, .form-input:focus, .form-textarea:focus {
            box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.5);
            border-color: #4299e1;
        }
        .time-slot-btn {
            transition: all 0.2s ease-in-out;
        }
        .time-slot-btn.selected {
            background-color: #3b82f6;
            color: white;
            transform: scale(1.05);
        }
        #toast {
            transition: opacity 0.5s, transform 0.5s;
        }
        .pin-dot {
            transition: background-color 0.2s ease-in-out;
        }
        .shake {
            animation: shake 0.5s cubic-bezier(.36,.07,.19,.97) both;
            transform: translate3d(0, 0, 0);
        }
        @keyframes shake {
            10%, 90% { transform: translate3d(-1px, 0, 0); }
            20%, 80% { transform: translate3d(2px, 0, 0); }
            30%, 50%, 70% { transform: translate3d(-4px, 0, 0); }
            40%, 60% { transform: translate3d(4px, 0, 0); }
        }
    </style>
</head>
<body class="antialiased text-gray-800">

    <!-- Pantalla de PIN -->
    <div id="pin-screen" class="fixed inset-0 bg-gray-800 bg-opacity-75 flex items-center justify-center z-50">
        <div class="bg-white p-8 rounded-2xl shadow-2xl text-center w-80">
            <h2 class="text-2xl font-bold mb-4 text-gray-700">Introducir PIN</h2>
            <p class="text-gray-500 mb-6">Introduce el PIN de 4 dígitos para acceder.</p>
            <div id="pin-display" class="flex justify-center space-x-4 mb-6">
                <div class="pin-dot h-4 w-4 bg-gray-300 rounded-full"></div>
                <div class="pin-dot h-4 w-4 bg-gray-300 rounded-full"></div>
                <div class="pin-dot h-4 w-4 bg-gray-300 rounded-full"></div>
                <div class="pin-dot h-4 w-4 bg-gray-300 rounded-full"></div>
            </div>
            <div id="pin-keypad" class="grid grid-cols-3 gap-4">
                <button data-key="1" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">1</button>
                <button data-key="2" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">2</button>
                <button data-key="3" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">3</button>
                <button data-key="4" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">4</button>
                <button data-key="5" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">5</button>
                <button data-key="6" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">6</button>
                <button data-key="7" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">7</button>
                <button data-key="8" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">8</button>
                <button data-key="9" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">9</button>
                <button data-key="clear" class="keypad-btn h-16 text-lg font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">Borrar</button>
                <button data-key="0" class="keypad-btn h-16 text-2xl font-semibold text-gray-700 bg-gray-100 rounded-lg hover:bg-gray-200 transition">0</button>
                <button data-key="enter" class="keypad-btn h-16 text-lg font-semibold text-white bg-blue-600 rounded-lg hover:bg-blue-700 transition">OK</button>
            </div>
            <p id="pin-error" class="text-red-500 text-sm mt-4 h-5"></p>
        </div>
    </div>

    <!-- Contenido principal de la aplicación -->
    <main id="app-content" class="hidden">
        <div class="container mx-auto p-4 md:p-8 max-w-7xl">
            <header class="text-center mb-8">
                <h1 class="text-4xl font-bold text-gray-700">Registro de Salidas al Baño</h1>
                <p class="text-lg text-gray-500 mt-2">Aplicación para el seguimiento del alumnado</p>
            </header>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Columna del formulario -->
                <div class="lg:col-span-1 bg-white p-6 rounded-2xl shadow-lg">
                    <h2 class="text-2xl font-semibold mb-6 border-b pb-4">Registrar Nueva Salida</h2>
                    <form id="bathroom-log-form" class="space-y-6">
                        <div>
                            <label for="grade-select" class="block text-sm font-medium text-gray-700 mb-1">Curso</label>
                            <select id="grade-select" name="grade" class="form-select block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500">
                                <option value="" disabled selected>Selecciona un curso...</option>
                            </select>
                        </div>

                        <div>
                            <label for="student-select" class="block text-sm font-medium text-gray-700 mb-1">Alumno/a</label>
                            <select id="student-select" name="student" class="form-select block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500" disabled>
                                <option value="" disabled selected>Primero selecciona un curso...</option>
                            </select>
                        </div>

                        <div>
                            <label for="teacher-select" class="block text-sm font-medium text-gray-700 mb-1">Profesor/a</label>
                            <select id="teacher-select" name="teacher" class="form-select block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500">
                                <option value="" disabled selected>Selecciona un profesor...</option>
                                <option>Alejandro</option>
                                <option>Carmen</option>
                                <option>César</option>
                                <option>Cristina</option>
                                <option>Jandro</option>
                                <option>Julia</option>
                                <option>Lorena</option>
                                <option>Mª José</option>
                                <option>Manuel</option>
                                <option>Mariló</option>
                                <option>Paqui</option>
                                <option>Rafaela</option>
                                <option>Rosario</option>
                                <option>Sebastián</option>
                                <option>Teresa</option>
                                <option>Toñi</option>
                                <option>Verónica</option>
                                <option>Otro/a</option>
                            </select>
                        </div>
                        
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Tipo de Clase</label>
                            <div id="class-type-selector" class="grid grid-cols-2 gap-3">
                                <button type="button" data-type="Clase habitual" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">Clase habitual</button>
                                <button type="button" data-type="Guardia" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">Guardia</button>
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Tramo Horario</label>
                            <div id="time-slots" class="grid grid-cols-3 gap-3">
                                <button type="button" data-hour="1ª hora" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">1ª hora</button>
                                <button type="button" data-hour="2ª hora" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">2ª hora</button>
                                <button type="button" data-hour="3ª hora" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">3ª hora</button>
                                <button type="button" data-hour="4ª hora" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">4ª hora</button>
                                <button type="button" data-hour="5ª hora" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">5ª hora</button>
                                <button type="button" data-hour="6ª hora" class="time-slot-btn py-2 px-3 border border-gray-300 rounded-md text-sm font-medium hover:bg-gray-100 focus:outline-none">6ª hora</button>
                            </div>
                        </div>

                        <div>
                            <label for="notes" class="block text-sm font-medium text-gray-700 mb-1">Observaciones (opcional)</label>
                            <textarea id="notes" name="notes" rows="3" class="form-textarea block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500" placeholder="Añadir alguna observación relevante..."></textarea>
                        </div>

                        <button type="submit" class="w-full bg-blue-600 text-white font-bold py-3 px-4 rounded-lg hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 shadow-md transition-transform transform hover:scale-105">
                            Registrar Salida
                        </button>
                    </form>
                </div>

                <!-- Columna de la tabla de registros -->
                <div class="lg:col-span-2 bg-white p-6 rounded-2xl shadow-lg">
                    <h2 class="text-2xl font-semibold mb-4 border-b pb-4">Historial de Salidas</h2>
                    <div class="overflow-x-auto">
                        <table class="min-w-full divide-y divide-gray-200">
                            <thead class="bg-gray-50">
                                <tr>
                                    <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Fecha y Hora</th>
                                    <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Curso</th>
                                    <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Alumno/a</th>
                                    <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Profesor/a</th>
                                    <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tipo</th>
                                    <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Observaciones</th>
                                </tr>
                            </thead>
                            <tbody id="log-table-body" class="bg-white divide-y divide-gray-200">
                               <!-- Las filas se insertarán aquí dinámicamente -->
                               <tr><td colspan="6" class="text-center py-10 text-gray-500">Cargando registros...</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </main>
    
    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-5 right-5 bg-green-500 text-white py-2 px-4 rounded-lg shadow-xl opacity-0 transform translate-y-10">
        <p>¡Salida registrada con éxito!</p>
    </div>


    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, addDoc, onSnapshot, serverTimestamp, query } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- DATOS DEL ALUMNADO ---
        const studentData = {
            "1º de E.S.O.": {
                tutor: "Carmen Rodríguez G.",
                students: ["Zaira Bermúdez V.", "Salma Calvente L.", "Salvador Cubiles S.", "Rafael Domínguez M.", "Alejandro Durán C.", "Nayla Durán M.", "Adriana Garcia M.", "María García P.", "Alejandro Guerrero M.", "Darío Jiménez J.", "Juan Jiménez R.", "Mónica Marin A.", "Lucía Mira S.", "María Molinillo C.", "Ainhoa Molinillo S.", "Daniela Palmero A.", "Lucía Porras G.", "Francisco Ramón D.", "Ian Sánchez G.", "Francisco Vázquez R.", "Israel Villalón J.", "María Villalón L."]
            },
            "2º de E.S.O.": {
                tutor: "Juan César Ruiz J.",
                students: ["Andrea Alejandro C.", "Sara Barriga M.", "Adriana Becerra R.", "Martín Castaño M.", "Elena García D.", "Iván García P.", "Daniel García S.", "Álvaro González P.", "Aitana Jiménez R.", "Mayra Lara B.", "Ana Lobato M.", "Natalia Marin B.", "Paloma Marín D.", "Míriam Martín B.", "África Moreno V.", "Mario Navarro G.", "Rafael Ponce L.", "Sergio Porras S.", "Sara Ramos L.", "Alexandro Sánchez L.", "Lorea Villegas G."]
            },
            "3º de E.S.O.": {
                tutor: "Julia Santos M.",
                students: ["Juan Aguilera M.", "Hugo Benítez B.", "Aitor Benítez C.", "Rocío Bermúdez L.", "Juan Camacho C.", "Alejandra González S.", "Nira Guanín Y.", "Delia Gutiérrez M.", "Helena Jiménez J.", "Antonio Laín D.", "Francisco Lebrón D.", "Yatziri Martínez D.", "Alejandro Moreno G.", "Saray Moreno P.", "Iván Prieto G.", "Miguel Ruiz S.", "Paola Salazar M.", "Iker Villegas G.", "Pedro Zamudio G."]
            },
            "4º de E.S.O.": {
                tutor: "Rafaela Fernandez D.",
                students: ["Adrián Becerra L.", "Mayra Benítez M.", "Silvia Castaño C.", "Jefry Durán M.", "Francisco Gallego A.", "Zaira García N.", "Juan Hormigo P.", "Idaira Márquez B.", "Paola Navarro C.", "Adrián Porras Z.", "Rafael Racero M.", "Miguel Sáenz C.", "Enrique Troya D.", "Álvaro Vázquez R.", "Rafael Villalón J."]
            }
        };

        // --- CONFIGURACIÓN DE FIREBASE ---
        // PASO IMPORTANTE: Pega aquí la configuración de tu proyecto de Firebase
        // que copiaste en el paso anterior.
        const firebaseConfig = {
            apiKey: "TU_API_KEY",
            authDomain: "TU_PROJECT_ID.firebaseapp.com",
            projectId: "TU_PROJECT_ID",
            storageBucket: "TU_PROJECT_ID.appspot.com",
            messagingSenderId: "TU_SENDER_ID",
            appId: "TU_APP_ID"
        };
        
        let app, auth, db;
        let selectedTimeSlot = null;
        let selectedClassType = null;

        async function initializeFirebase() {
            try {
                app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);
                
                await signInAnonymously(auth);
                console.log("Signed in anonymously.");
                loadLogs();

            } catch (error) {
                console.error("Firebase initialization error:", error);
                // Opcional: mostrar un error en la interfaz si Firebase no carga
                document.getElementById('app-content').innerHTML = '<p class="text-center text-red-500 p-8">Error: No se pudo conectar a la base de datos. Asegúrate de que la configuración de Firebase es correcta.</p>';
            }
        }
        
        // --- REFERENCIAS DEL DOM ---
        const pinScreen = document.getElementById('pin-screen');
        const appContent = document.getElementById('app-content');
        const pinDisplay = document.getElementById('pin-display');
        const pinKeypad = document.getElementById('pin-keypad');
        const pinError = document.getElementById('pin-error');
        
        const gradeSelect = document.getElementById('grade-select');
        const studentSelect = document.getElementById('student-select');
        const teacherSelect = document.getElementById('teacher-select');
        const timeSlotsContainer = document.getElementById('time-slots');
        const classTypeSelector = document.getElementById('class-type-selector');
        const notesTextarea = document.getElementById('notes');
        const form = document.getElementById('bathroom-log-form');
        const logTableBody = document.getElementById('log-table-body');
        const toast = document.getElementById('toast');

        // --- LÓGICA DEL PIN ---
        let currentPin = "";
        const correctPin = "2025";

        function updatePinDisplay() {
            pinError.textContent = '';
            for (let i = 0; i < pinDisplay.children.length; i++) {
                const dot = pinDisplay.children[i];
                if (i < currentPin.length) {
                    dot.classList.add('bg-blue-500');
                    dot.classList.remove('bg-gray-300');
                } else {
                    dot.classList.add('bg-gray-300');
                    dot.classList.remove('bg-blue-500');
                }
            }
        }
        
        function checkPin() {
            if (currentPin === correctPin) {
                pinScreen.classList.add('hidden');
                appContent.classList.remove('hidden');
                // Inicializar la app principal
                populateGrades();
                initializeFirebase();
            } else {
                pinDisplay.classList.add('shake');
                pinError.textContent = 'PIN incorrecto. Inténtalo de nuevo.';
                currentPin = "";
                setTimeout(() => {
                    pinDisplay.classList.remove('shake');
                    updatePinDisplay();
                }, 500);
            }
        }

        pinKeypad.addEventListener('click', (e) => {
            const key = e.target.dataset.key;
            if (!key) return;

            if (key === 'enter') {
                checkPin();
            } else if (key === 'clear') {
                currentPin = "";
                updatePinDisplay();
            } else if (currentPin.length < 4) {
                currentPin += key;
                updatePinDisplay();
            }
        });

        // --- LÓGICA DE LA APLICACIÓN ---
        
        function populateGrades() {
            Object.keys(studentData).forEach(grade => {
                const option = document.createElement('option');
                option.value = grade;
                option.textContent = grade;
                gradeSelect.appendChild(option);
            });
        }

        function populateStudents(grade) {
            studentSelect.innerHTML = '<option value="" disabled selected>Selecciona un/a alumno/a...</option>';
            if (grade && studentData[grade]) {
                studentData[grade].students.sort().forEach(student => {
                    const option = document.createElement('option');
                    option.value = student;
                    option.textContent = student;
                    studentSelect.appendChild(option);
                });
                studentSelect.disabled = false;
            } else {
                studentSelect.disabled = true;
            }
        }
        
        function showToast() {
            toast.classList.remove('opacity-0', 'translate-y-10');
            toast.classList.add('opacity-100', 'translate-y-0');
            setTimeout(() => {
                toast.classList.remove('opacity-100', 'translate-y-0');
                toast.classList.add('opacity-0', 'translate-y-10');
            }, 3000);
        }

        async function handleFormSubmit(e) {
            e.preventDefault();
            
            const grade = gradeSelect.value;
            const student = studentSelect.value;
            const teacher = teacherSelect.value;
            const notes = notesTextarea.value.trim();

            if (!grade || !student || !teacher || !selectedTimeSlot || !selectedClassType) {
                console.warn("Por favor, completa todos los campos requeridos.");
                return;
            }

            try {
                const logsCollection = collection(db, "bathroom_logs");
                await addDoc(logsCollection, {
                    grade,
                    student,
                    teacher,
                    classType: selectedClassType,
                    timeSlot: selectedTimeSlot,
                    notes,
                    createdAt: serverTimestamp()
                });
                
                form.reset();
                studentSelect.innerHTML = '<option value="" disabled selected>Primero selecciona un curso...</option>';
                studentSelect.disabled = true;
                document.querySelector('.time-slot-btn.selected')?.classList.remove('selected');
                selectedTimeSlot = null;
                document.querySelector('#class-type-selector .selected')?.classList.remove('selected');
                selectedClassType = null;
                showToast();

            } catch (error) {
                console.error("Error al añadir el registro: ", error);
            }
        }
        
        function loadLogs() {
            const logsCollection = collection(db, "bathroom_logs");
            const q = query(logsCollection);

            onSnapshot(q, (snapshot) => {
                logTableBody.innerHTML = '';
                const logs = [];
                snapshot.forEach(doc => {
                    logs.push({ id: doc.id, ...doc.data() });
                });
                
                logs.sort((a, b) => b.createdAt?.toMillis() - a.createdAt?.toMillis());

                if (logs.length === 0) {
                    logTableBody.innerHTML = '<tr><td colspan="6" class="text-center py-10 text-gray-500">Aún no hay registros.</td></tr>';
                    return;
                }
                
                logs.forEach(log => {
                    const tr = document.createElement('tr');
                    tr.classList.add('hover:bg-gray-50');

                    const date = log.createdAt ? log.createdAt.toDate().toLocaleString('es-ES', {
                        day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit'
                    }) : 'N/A';
                    
                    tr.innerHTML = `
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">${date} - ${log.timeSlot}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${log.grade}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">${log.student}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${log.teacher}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${log.classType || '—'}</td>
                        <td class="px-6 py-4 whitespace-normal text-sm text-gray-500 max-w-xs break-words">${log.notes || '—'}</td>
                    `;
                    logTableBody.appendChild(tr);
                });
            }, (error) => {
                console.error("Error al cargar los registros: ", error);
                logTableBody.innerHTML = '<tr><td colspan="6" class="text-center py-10 text-red-500">Error al cargar los datos. Revisa la consola.</td></tr>';
            });
        }
        
        // --- EVENT LISTENERS ---
        gradeSelect.addEventListener('change', (e) => {
            populateStudents(e.target.value);
        });

        timeSlotsContainer.addEventListener('click', (e) => {
            if (e.target.classList.contains('time-slot-btn')) {
                const currentSelected = timeSlotsContainer.querySelector('.selected');
                if (currentSelected) {
                    currentSelected.classList.remove('selected');
                }
                e.target.classList.add('selected');
                selectedTimeSlot = e.target.dataset.hour;
            }
        });

        classTypeSelector.addEventListener('click', (e) => {
            if (e.target.classList.contains('time-slot-btn')) {
                const currentSelected = classTypeSelector.querySelector('.selected');
                if (currentSelected) {
                    currentSelected.classList.remove('selected');
                }
                e.target.classList.add('selected');
                selectedClassType = e.target.dataset.type;
            }
        });
        
        form.addEventListener('submit', handleFormSubmit);

        // La inicialización ahora se llama después de introducir el PIN correcto
    </script>

</body>
</html>
