<script setup>
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
</script>

<template>
    <div>
        <div class="p-6 lg:p-8 bg-[#F5F4EB] border-b  border-gray-200">
            <ApplicationLogo class="block h-12 w-auto mb-12 " />

            <h1 class="mt-8 text-2xl font-medium text-gray-900 mb-0">
                Bienvenido a la plataforma de la Universidad Mariano Gálvez!
            </h1>

            <p class="mt-6 text-gray-500 leading-relaxed">
                Creemos en el poder de la educación y la tecnología para transformar vidas.
                Utiliza esta plataforma para organizar tus tareas, acceder a recursos y
                mantenerte conectado con tu aprendizaje.
            </p>
        </div>

        <div class="bg-gray-200 bg-opacity-25 grid grid-cols-1 md:grid-cols-2 gap-6 lg:gap-8 p-6 lg:p-8">
            <div>
                <div class="flex items-center">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" class="size-6 stroke-gray-400">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25" />
                    </svg>
                    <h2 class="ms-3 text-xl font-semibold text-gray-900">
                        <a href="https://umg.edu.gt/">Portal</a>
                    </h2>
                </div>

                <p class="mt-4 text-gray-500 text-sm leading-relaxed">
                    Accede a tu portal de estudiante para consultar calificaciones, horarios y más.
                    Mantente al día con tus actividades académicas y aprovecha al máximo tu experiencia educativa.
                </p>

                <!-- <p class="mt-4 text-sm">
                    <a href="https://laravel.com/docs" class="inline-flex items-center font-semibold text-indigo-700">
                        Explore the documentation

                        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" class="ms-1 size-5 fill-indigo-500">
                            <path fill-rule="evenodd" d="M5 10a.75.75 0 01.75-.75h6.638L10.23 7.29a.75.75 0 111.04-1.08l3.5 3.25a.75.75 0 010 1.08l-3.5 3.25a.75.75 0 11-1.04-1.08l2.158-1.96H5.75A.75.75 0 015 10z" clip-rule="evenodd" />
                        </svg>
                    </a>
                </p> -->
            </div>

            <div>
                <div class="flex items-center">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" class="size-6 stroke-blue-400">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25" />
                    </svg>
                    <h2 class="ms-3 text-xl font-semibold text-gray-900">
                        Recursos Académicos
                    </h2>
                </div>
                <p class="mt-4 text-gray-500 text-sm leading-relaxed">
                    Accede a materiales de estudio, libros digitales y enlaces útiles para tus cursos de Ingeniería en Sistemas.
                </p>
            </div>

            <div>
                <div class="flex items-center">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" class="size-6 stroke-green-400">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                    </svg>
                    <h2 class="ms-3 text-xl font-semibold text-gray-900">
                        Calendario de Actividades
                    </h2>
                </div>
                <p class="mt-4 text-gray-500 text-sm leading-relaxed">
                    Consulta fechas importantes como exámenes, entregas de proyectos y eventos académicos. ¡No pierdas ninguna fecha clave!
                </p>
            </div>

            <div>
                <div class="flex items-center">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" class="size-6 stroke-yellow-400">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5zm0 0v6m0 0H6m6 0h6" />
                    </svg>
                    <h2 class="ms-3 text-xl font-semibold text-gray-900">
                        Soporte y Tutorías
                    </h2>
                </div>
                <p class="mt-4 text-gray-500 text-sm leading-relaxed">
                    ¿Tienes dudas? Solicita ayuda a tus profesores o accede a sesiones de tutoría para reforzar tus conocimientos.
                </p>
            </div>
        </div>
    </div>
</template>
