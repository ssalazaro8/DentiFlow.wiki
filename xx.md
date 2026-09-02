`<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
  <title>DentiFlow - Registrar Clínica Dental</title>
</head>
<body class="bg-[#f1f5f9] flex font-sans min-h-screen items-center justify-center p-6">
  <main class="w-full max-w-3xl">
    <div class="mb-6 flex items-center justify-between">
      <div class="flex items-center space-x-3">
        <i class="fa-solid fa-tooth text-[rgb(20,184,166)] text-3xl"></i>
        <div>
          <h2 class="text-2xl font-extrabold text-slate-800">Registrar Nueva Clínica Dental</h2>
          <p class="text-xs text-slate-500 font-medium">Crea tu cuenta para comenzar a gestionar casos e interactuar con laboratorios.</p>
        </div>
      </div>
      <a href="#" class="text-xs text-slate-400 hover:text-slate-600 font-bold flex items-center space-x-1">
        <i class="fa-solid fa-arrow-left"></i><span>Volver al Login</span>
      </a>
    </div>

    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 p-8">
      <form class="space-y-6" onsubmit="return false;">
        <!-- Sección 1: Información de la Clínica -->
        <div>
          <h3 class="text-xs font-bold text-[rgb(13,148,136)] uppercase tracking-wider mb-4 border-b border-slate-100 pb-2">
            1. Datos de la Clínica
          </h3>
          <div class="grid grid-cols-2 gap-4">
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Nombre de la Clínica *</label>
              <input type="text" placeholder="Ej: Odontología San Martín" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">NIT / Identificación Fiscal *</label>
              <input type="text" placeholder="Ej: 900.123.456-7" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Teléfono de Contacto *</label>
              <input type="text" placeholder="+57 300 000 0000" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Dirección de la Sede *</label>
              <input type="text" placeholder="Calle 10 # 40-20, Medellín" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
          </div>
        </div>

        <!-- Sección 2: Odontólogo Responsable / Usuario -->
        <div>
          <h3 class="text-xs font-bold text-[rgb(13,148,136)] uppercase tracking-wider mb-4 border-b border-slate-100 pb-2">
            2. Usuario Administrador / Odontólogo Líder
          </h3>
          <div class="grid grid-cols-2 gap-4">
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Nombre Completo *</label>
              <input type="text" placeholder="Dr. Juan Fernando Duque" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Registro Profesional / TP</label>
              <input type="text" placeholder="Ej: TP-104928" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Correo Electrónico (Login) *</label>
              <input type="email" placeholder="contacto@clinica.com" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-600 uppercase mb-1">Contraseña *</label>
              <input type="password" placeholder="••••••••••••" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-[rgb(20,184,166)]">
            </div>
          </div>
        </div>

        <!-- Botones de Acción -->
        <div class="flex justify-end space-x-3 pt-4 border-t border-slate-100">
          <button type="button" class="px-5 py-2.5 bg-slate-100 text-slate-600 hover:bg-slate-200 rounded-lg text-xs font-bold transition-colors">
            Cancelar
          </button>
          <button type="submit" class="px-6 py-2.5 bg-[rgb(13,148,136)] text-white hover:bg-[rgb(15,118,110)] rounded-lg text-xs font-bold shadow-md transition-colors">
            Completar Registro de Clínica
          </button>
        </div>
      </form>
    </div>
  </main>
</body>
</html>`