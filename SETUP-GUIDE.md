# Guía COMPLETA - Sistema de Venta de Entradas (Paso a Paso)

## ¿Qué vamos a crear?
Un sistema web donde múltiples personas pueden vender entradas desde diferentes dispositivos (celulares, tablets, computadoras) para eventos de Anime, Gaming y K-Pop.

## PARTE 1: Configurar la Base de Datos (Supabase)

### Paso 1: Crear cuenta en Supabase
1. Ve a [supabase.com](https://supabase.com)
2. Haz clic en "Start your project" 
3. Regístrate con tu email
4. Haz clic en "New Project"
5. Elige un nombre: "ticket-system"
6. Crea una contraseña fuerte
7. Selecciona región más cercana
8. Haz clic en "Create new project"

### Paso 2: Crear las tablas de la base de datos
1. En tu proyecto de Supabase, busca "SQL Editor" en el menú izquierdo
2. Haz clic en "New query"
3. Copia y pega este código:

\`\`\`sql
-- Crear tabla de usuarios
CREATE TABLE users (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  role VARCHAR(50) DEFAULT 'seller',
  created_at TIMESTAMP DEFAULT NOW()
);

-- Crear tabla de eventos
CREATE TABLE events (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  date DATE NOT NULL,
  time TIME NOT NULL,
  location VARCHAR(255) NOT NULL,
  price INTEGER NOT NULL,
  category VARCHAR(100) NOT NULL,
  image_url TEXT,
  available_tickets INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Crear tabla de compras
CREATE TABLE purchases (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  event_id INTEGER REFERENCES events(id),
  quantity INTEGER NOT NULL,
  total_price INTEGER NOT NULL,
  seller_name VARCHAR(255),
  purchase_date TIMESTAMP DEFAULT NOW()
);

-- Insertar eventos de ejemplo
INSERT INTO events (title, description, date, time, location, price, category, available_tickets, image_url) VALUES
('Anime Expo 2024', 'La convención de anime más grande del año con cosplay y actividades', '2024-04-15', '10:00', 'Centro de Convenciones', 35000, 'Anime', 500, '/anime-convention-colorful-cosplay.png'),
('Gaming Tournament Pro', 'Torneo de esports profesional con premios en efectivo', '2024-04-22', '14:00', 'Arena Gaming', 25000, 'Gaming', 300, '/gaming-tournament-esports-arena.png'),
('K-Pop Festival', 'Concierto con grupos tributo y covers de tus artistas favoritos', '2024-05-01', '19:00', 'Estadio Municipal', 45000, 'K-Pop', 800, '/kpop-concert-stage-lights-colorful.png'),
('Retro Gaming Night', 'Noche de videojuegos clásicos y arcade', '2024-04-30', '18:00', 'Gaming Lounge', 15000, 'Gaming', 200, '/retro-gaming-arcade-machines-neon.png');
\`\`\`

4. Haz clic en "Run" para ejecutar
5. Deberías ver "Success. No rows returned"

### Paso 3: Obtener las claves de conexión
1. En Supabase, ve a "Settings" (Configuración) en el menú izquierdo
2. Haz clic en "API"
3. Copia estos dos valores:
   - **Project URL**: algo como `https://abcdefgh.supabase.co`
   - **anon public**: una clave larga que empieza con `eyJ...`

## PARTE 2: Configurar Next.js y el Servidor

### Paso 4: Subir el código a GitHub
1. Ve a [github.com](https://github.com) y crea una cuenta
2. Haz clic en "New repository"
3. Nombre: "ticket-system"
4. Marca "Public"
5. Haz clic en "Create repository"
6. Descarga el código de este proyecto como ZIP
7. Descomprime y sube los archivos a tu repositorio

### Paso 5: Desplegar en Vercel (Tu servidor web)
1. Ve a [vercel.com](https://vercel.com)
2. Regístrate con tu cuenta de GitHub
3. Haz clic en "New Project"
4. Selecciona tu repositorio "ticket-system"
5. Haz clic en "Deploy"

### Paso 6: Configurar las variables de entorno
1. En Vercel, ve a tu proyecto
2. Haz clic en "Settings"
3. Busca "Environment Variables"
4. Agrega estas dos variables:
   - **Name**: `NEXT_PUBLIC_SUPABASE_URL` **Value**: (pega tu Project URL de Supabase)
   - **Name**: `NEXT_PUBLIC_SUPABASE_ANON_KEY` **Value**: (pega tu anon public key)
5. Haz clic en "Redeploy" para aplicar cambios

## PARTE 3: Conectar Múltiples Dispositivos

### ¿Cómo funciona?
- Tu sistema estará en una URL como: `https://ticket-system-abc123.vercel.app`
- Cualquier persona con esa URL puede acceder desde cualquier dispositivo
- Todos los datos se sincronizan automáticamente

### Para conectar otros vendedores:
1. **Comparte la URL** de tu sistema con otros vendedores
2. **Cada vendedor se registra** con su propio email
3. **Todos ven los mismos eventos** y el inventario se actualiza en tiempo real
4. **Las ventas se registran** con el nombre del vendedor

### Configuración por tipo de evento:

**Para eventos de Anime:**
- Vendedores en la entrada de convenciones
- Personal en tiendas de manga/anime
- Promotores en redes sociales

**Para eventos Gaming:**
- Vendedores en tiendas de videojuegos
- Personal en cyber cafés
- Organizadores de torneos locales

**Para eventos K-Pop:**
- Vendedores en tiendas de música
- Fan clubs oficiales
- Promotores en redes sociales

## PARTE 4: Usar el Sistema

### Para Vendedores:
1. Abrir la URL en cualquier dispositivo
2. Registrarse con email y nombre
3. Buscar eventos por categoría
4. Agregar entradas al carrito
5. Procesar la venta
6. El inventario se actualiza automáticamente

### Para Administradores:
1. Pueden ver todas las ventas
2. Agregar nuevos eventos
3. Modificar precios y disponibilidad
4. Ver reportes de ventas por vendedor

## Costos y Límites:
- **Supabase**: Gratis hasta 50,000 operaciones/mes
- **Vercel**: Gratis para proyectos personales
- **Capacidad**: Hasta 100 usuarios simultáneos
- **Almacenamiento**: 500MB gratis

## Próximos Pasos Opcionales:
1. **Pagos reales**: Integrar Stripe o MercadoPago
2. **Tickets PDF**: Generar comprobantes descargables
3. **Códigos QR**: Para validar entradas
4. **Notificaciones**: Emails automáticos
5. **Reportes**: Estadísticas de ventas detalladas

## Soporte:
Si tienes problemas:
1. Revisa que las variables de entorno estén correctas
2. Verifica que las tablas se crearon en Supabase
3. Asegúrate de que el proyecto se desplegó correctamente en Vercel
