<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <title>WavesRolePlay</title>

  <!-- Tailwind -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

  <style>
    body {
      font-family: 'Poppins', sans-serif;
    }
  </style>
</head>

<body class="bg-black text-white">

  <!-- TŁO -->
  <div class="relative h-screen w-full">

    <img src="https://images.unsplash.com/photo-1508057198894-247b23fe5ade"
         class="absolute w-full h-full object-cover">

    <div class="absolute w-full h-full bg-black/70 backdrop-blur-sm"></div>

    <!-- CONTENT -->
    <div class="relative z-10 flex flex-col items-center justify-center h-full text-center px-4">

      <h1 class="text-6xl font-bold mb-4">WavesRolePlay</h1>

      <p class="text-xl max-w-xl mb-6">
        Dołącz do świata Roleplayowego, w którym Twoje decyzje mają znaczenie.
      </p>

      <!-- BUTTONY -->
      <div class="flex gap-4">

        <a href="fivem://connect/WavesRolePlay"
           class="bg-green-500 hover:bg-green-600 px-6 py-3 rounded-xl font-semibold transition">
          Połącz z serwerem
        </a>

       <a href="https://discord.gg/wavesroleplay"
  	 target="_blank"
   	class="bg-indigo-600 hover:bg-indigo-700 px-6 py-3 rounded-xl">
  	Wejdź na Discord
      </a>

      </div>

      <!-- STATUS -->
      <div class="mt-8 flex gap-4 text-sm text-gray-300">
        <span id="players">Gracze: --</span>
        <span>Status: Online</span>
      </div>

    </div>
  </div>

  <!-- JS -->
  <script>
    //
    document.getElementById("players").innerText = "Gracze: 128";
  </script>

</body>
</html>
</html>
