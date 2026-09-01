graph TD
    subgraph LoginView["Vista 1: Autenticación de Usuario (Login)"]
        direction TB
        
        subgraph HeaderBar["Encabezado"]
            L["Logo DentiFlow"]
        end
        
        subgraph Card["Contenedor de Formulario (Card Centrada)"]
            T["Título: Iniciar Sesión"]
            F1["[ Campo Texto: Correo electrónico / Usuario ]"]
            F2["[ Campo Password: Contraseña ]"]
            B1["[ Botón: Iniciar Sesión ]"]
            Link1["[ Enlace: ¿Olvidaste tu contraseña? ]"]
            
            T --> F1 --> F2 --> B1 --> Link1
        end
        
        subgraph Feedback["Retroalimentación"]
            M1[/"Alerta Toast: Credenciales incorrectas / Acceso concedido"\]
        end

        B1 -.-> Feedback
    end