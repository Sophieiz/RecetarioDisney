<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>El Recetario Encantado de Disney</title>
    <link rel="stylesheet" href="styles.css">
    <script src="scripts.js"></script>
</head>
<body>

    <header>
        <h1>El Recetario Encantado de Disney</h1>
        <p>¡Descubre la magia de la cocina!</p>
    </header>

    <main>
        <section id="menu-recetas">
            <h2> ¡Selecciona tu receta Disney favorita! </h2>
            <div class="galeria-recetas">
                
                <div class="tarjeta-receta" data-pelicula="ratatouille" data-color="#D85548" data-color-secundario="#F9C76B">
                    <img src="IMG/remy1.jpg" alt="Remy">
                    <h3> Ratatouille</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="tiana" data-color="#55a630" data-color-secundario="#ffe066"> 
                    <img src="IMG/tiana1.0.jpg" alt="Tiana">
                    <h3> Beignets de Tiana</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="ladamayelvagabundo" data-color="#A02020" data-color-secundario="#ffffff"> 
                    <img src="IMG/ladamayelvagabundo1.jpg" alt="Spaghetti y Albóndigas">
                    <h3> Spaghetti con Albóndigas</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="labellaylabestia" data-color="#2D5580" data-color-secundario="#f8d562"> 
                    <img src="IMG/labellaylabestia1.jpg" alt="Grey Stuff (Mousse gris)">
                    <h3> Grey Stuff (Mousse gris)</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="blancanieves" data-color="#CC0000" data-color-secundario="#f8d562"> 
                    <img src="IMG/blancanieves1.jpg" alt="Manzana Caramelizada">
                    <h3> Manzana Caramelizada</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="alicia" data-color="#336699" data-color-secundario="#FFD700"> 
                    <img src="IMG/aliciaenelpaisdelasmaravillas1.jpg" alt="Pastel Eat Me">
                    <h3> Pastel "Eat Me"</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="cenicienta" data-color="#00AEEF" data-color-secundario="#FF8C00"> 
                    <img src="IMG/cenicienta1.jpg" alt="Crema de Calabaza">
                    <h3> Crema de Calabaza</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="aladdin" data-color="#6A5ACD" data-color-secundario="#f8d562"> 
                    <img src="IMG/aladin1.0.jpg" alt="Baklava">
                    <h3> Baklava</h3>
                </div>
                
                <div class="tarjeta-receta" data-pelicula="mulan" data-color="#790203" data-color-secundario="#F0E68C"> 
                    <img src="IMG/mulan1.0.jpg" alt="Dumplings"> 
                    <h3> Dumplings</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="moana" data-color="#008080" data-color-secundario="#ea9caf"> 
                    <img src="IMG/moana1.0.jpg" alt="Cerdo Asado">
                    <h3> Cerdo Asado Estilo Isla</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="toystory" data-color="#FF4500" data-color-secundario="#77c4fc"> 
                    <img src="IMG/toystory1.0.jpg" alt="Pizza de Pizza Planet">
                    <h3> Pizza de Pizza Planet</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="winniethepooh" data-color="#FFD700" data-color-secundario="#664816"> 
                    <img src="IMG/winniethepooh1.jpg" alt="Galletas de Miel">
                    <h3> Galletas de Miel</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="aristogatos" data-color="#C70039" data-color-secundario="#FFC300"> 
                    <img src="IMG/aristogatos1.jpg" alt="Crêpes">
                    <h3> Crêpes</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="peterpan" data-color="#006400" data-color-secundario="#FFD700"> 
                    <img src="IMG/peterpan1.jpg" alt="Scones">
                    <h3> Scones</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="librodelaselva" data-color="#556B2F" data-color-secundario="#F0E68C"> 
                    <img src="IMG/librodelaselva1.jpg" alt="Plátanos Glaseados">
                    <h3> Plátanos Glaseados</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="coco" data-color="#FF5733" data-color-secundario="#FFC300"> 
                    <img src="IMG/coco2.0.jpg" alt="Pan de Muerto">
                    <h3> Pan de Muerto</h3>
                </div>

                <div class="tarjeta-receta" data-pelicula="valiente" data-color="#30475e" data-color-secundario="#FFC300"> 
                    <img src="IMG/merida1.jpg" alt="Tartas Escocesas">
                    <h3> Tartas Escocesas</h3>
                </div>

            </div>
        </section>

        <section id="detalle-receta" class="oculto">
            <button id="cerrar-detalle" class="btn-volver">← Volver al Menú</button>

            <h2 id="titulo-receta-detalle"></h2>
            
            <div class="header-detalle">
                <img id="imagen-detalle" src="" alt="Imagen de la receta" class="imagen-detalle-receta">
                <p id="descripcion-detalle">Descripción de la receta.</p>
            </div>


            <div class="tabs">
                <button class="tab-button active" data-tab="ingredientes"> Ingredientes</button>
                <button class="tab-button" data-tab="pasos"> Preparación Paso a Paso</button>
            </div>

            <div class="contenido-receta">
                
                <div id="tab-ingredientes" class="tab-content active">
                    <div class="lista-ingredientes">
                        <h4>Lista de Ingredientes</h4>
                        <ul id="lista-ingredientes-salsa"></ul>
                        <ul id="lista-ingredientes-verduras"></ul>
                        <ul id="lista-ingredientes-vinagreta"></ul>
                    </div>
                </div>

                <div id="tab-pasos" class="tab-content oculto">
                    <ol id="lista-pasos"></ol>
                </div>
            </div>
            
        </section>
    </main>

    <footer>
        <p> Recetario con magia Disney</p>
    </footer>
</body>
</html>



@import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@400;600;700&display=swap');

        :root {
            --color-secundario: #f8d562; 
            --color-fondo: #f8f8ff;
            --color-texto-claro: #ffffff;
            --color-texto-oscuro: #000000;
            --color-borde-suave: #ccc;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #b5d5ff 0%, #ffffff 100%); 
            color: var(--color-texto-oscuro);
            margin: 0;
            padding: 0;
            line-height: 1.6;
            transition: background-color 0.5s ease-in-out; 
           
        }
     
        header {
            background-color: var(--color-principal);
            color: white;
            padding: 15px 10px;
            text-align: center;
            box-shadow: 0 6px 10px rgba(0, 0, 0, 0.2);
            position: sticky;
            top: 0;
            z-index: 10;
        }

        header h1 {
            font-family: 'Dancing Script', cursive; 
            font-size: 3.5em; 
            color: var(--color-secundario); 
            text-shadow: 0 0 5px rgb(255, 255, 255), 
                         0 0 10px rgb(255, 255, 255); 
            margin: 0;
        }

        header p {
            margin-top: 5px;
            font-size: 1.1em;
            letter-spacing: 1px;
            color: #fff;
        }

       

        main {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
        }

        h2 {
            text-align: center;
            font-size: 2em;
            color: var(--color-principal);
            margin-bottom: 40px;
            border-bottom: 2px solid var(--color-secundario);
            padding-bottom: 10px;
        }

        .galeria-recetas {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
            padding: 20px 0;
        }

        .tarjeta-receta {
            width: 300px;
            background-color: var(--color-texto-claro);
            border-radius: 20px; 
            overflow: hidden;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
            transition: transform 0.4s cubic-bezier(0.25, 0.8, 0.25, 1), box-shadow 0.4s, border-color 0.4s; 
            text-align: center;
            border: 4px solid var(--color-principal); 
        }

        .tarjeta-receta img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
            transition: filter 0.4s;
        }

        .tarjeta-receta h3 {
            margin: 15px 10px;
            font-size: 1.3em;
            color: var(--color-principal);
        }

        .tarjeta-receta:hover {
            transform: translateY(-5px) scale(1.04); 
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3);
            border-color: var(--color-secundario); 
        }

        .tarjeta-receta:hover img {
            filter: brightness(1.05); 
        }
        

        #detalle-receta {
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.25);
            transition: all 0.7s ease-in-out; 
            color: var(--color-texto-claro); 
            min-height: 70vh;
        }

        #detalle-receta h2 {
            font-family: 'Dancing Script', cursive;
            font-size: 3em;
            color: var(--color-secundario); 
            text-shadow: 1px 1px 2px var(--color-texto-oscuro);
            border-bottom: none;
        }

        #detalle-receta h4, #detalle-receta p {
            color: var(--color-texto-claro); 
            text-shadow: 1px 1px 1px rgba(0, 0, 0, 0.4);
        }

        .header-detalle {
            display: flex;
            gap: 40px;
            align-items: center;
            margin-bottom: 30px;
            padding: 20px;
            background-color: rgba(255, 255, 255, 0.1); 
            border-radius: 15px;
        }

        .imagen-detalle-receta {
            width: 250px;
            height: 250px;
            border-radius: 50%; 
            object-fit: cover;
            box-shadow: 0 0 15px rgba(255, 255, 255, 0.7);
        }

        .btn-volver {
            background: var(--color-secundario);
            color: var(--color-principal); 
            border: none;
            padding: 12px 25px;
            border-radius: 30px; 
            cursor: pointer;
            font-weight: 700;
            margin-bottom: 25px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transition: all 0.3s;
        }

        .btn-volver:hover {
            background: #ffe082; 
            transform: translateY(-2px);
        }

        .tabs {
            display: flex;
            margin-bottom: 0; 
        }

        .tab-button {
            flex-grow: 1;
            background-color: rgba(255, 255, 255, 0.2); 
            color: var(--color-texto-claro); 
            border: none;
            padding: 15px 20px;
            cursor: pointer;
            font-size: 1.1em;
            font-weight: 600;
            transition: all 0.3s;
            border-radius: 10px 10px 0 0;
            outline: none;
            margin-right: 5px; 
            opacity: 0.8;
        }
        
        .tab-button:last-child {
            margin-right: 0;
        }

        .tab-button:hover {
            background-color: rgba(255, 255, 255, 0.4);
            opacity: 1;
        }

        .tab-button.active {
            background-color: var(--color-secundario); 
            color: var(--color-principal); 
            box-shadow: 0 -3px 10px rgba(0, 0, 0, 0.3);
            opacity: 1;
        }

        .tab-content {
            background-color: var(--color-secundario); 
            padding: 30px;
            border-radius: 0 15px 15px 15px;
            color: var(--color-texto-oscuro); 
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .tab-content h4 {
            color: var(--color-principal);
            border-bottom: 1px dashed var(--color-principal);
            padding-bottom: 5px;
            margin-top: 20px;
        }

        .oculto {
            display: none;
        }


      const RECETAS = {
        "ratatouille": {
            titulo: "🥘 Ratatouille",
            color: "#D85548", 
            colorSecundario: "#F9C76B", 
            descripcion: "La receta que cautivó al crítico Anton Ego. Un clásico de verduras al horno, elegante y aromático.",
            imagenDetalle: "IMG/RATATOUILE2.0.jpg",
            ingredientesSalsa: ["2 cdas de aceite de oliva", "½ cebolla picada", "2 dientes de ajo picados", "1 pimentón rojo picado", "1 tomate picado", "Sal, pimienta, 1 cdita de tomillo, 1 hoja de laurel (opcional)"],
            ingredientesVerduras: ["1 berenjena", "1 zucchini verde", "1 zucchini amarillo (opcional)", "2 tomates grandes", "Aceite de oliva", "Sal, pimienta", "Orégano o tomillo"],
            ingredientesVinagreta: ["2 cdas de aceite de oliva", "1 cda de vinagre balsámico o de vino", "1 cdita de ajo picado", "Perejil o albahaca picada"],
            pasos: [" Prepara la salsa base: Sofreír la cebolla y el ajo. Agregar pimentón, tomate, sal, pimienta y hierbas. Cocinar 15 minutos.", " Corta las verduras: Cortar la berenjena, los zucchinis y los tomates en rodajas muy finas.", " Acomoda el ratatouille: Colocar la salsa en una fuente. Alternar las rodajas de verdura en espiral sobre la salsa.", " Hornea: Rociar con aceite de oliva, salpimentar y hornear a 180°C durante 45 minutos, cubierto con papel de aluminio. Quitar el papel los últimos 10 minutos.", " Prepara la vinagreta: Mezclar todos los ingredientes de la vinagreta y rociar sobre el ratatouille antes de servir."]
        },
        "tiana": {
            titulo: "🐸 Beignets de Tiana",
            color: "#55a630", 
            colorSecundario: "#ffe066", 
            descripcion: "¡La masa frita favorita de Nueva Orleans! Esponjosos, calientes y cubiertos con toneladas de azúcar glass.",
            imagenDetalle: "IMG/tiana2.0.jpg",
            ingredientesSalsa: ["1 taza de agua tibia (38°C)", "½ taza de leche tibia", "¼ taza de azúcar", "1 paquete de levadura seca activa", "1 huevo grande", "1 cdita de sal", "4 tazas de harina de trigo", "¼ taza de mantequilla derretida"],
            ingredientesVerduras: ["Aceite vegetal (para freír)", "Azúcar glass (para espolvorear)"],
            ingredientesVinagreta: [],
            pasos: [" Activar la levadura: Disolver la levadura y el azúcar en el agua tibia y dejar reposar 10 minutos hasta que burbujee.", " Preparar la masa: Mezclar la leche, el huevo, la sal y la mantequilla con la mezcla de levadura. Agregar la harina y amasar hasta obtener una masa suave. Dejar levar 1-2 horas.", " Cortar y freír: Extender la masa hasta 5 mm de grosor y cortar en cuadrados. Freír en aceite caliente a 180°C hasta que estén dorados por ambos lados.", " Servir: Escurrir sobre papel absorbente y espolvorear generosamente con azúcar glass. Servir inmediatamente."]
        },
        
        "ladamayelvagabundo": {
            titulo: "🍝 Spaghetti con Albóndigas",
            color: "#A02020", 
            colorSecundario: "#ffffff",
            descripcion: "El clásico romántico de La Dama y el Vagabundo. Un plato abundante de pasta y albóndigas en salsa de tomate.",
            imagenDetalle: "IMG/ladamayelvagabundo2.jpg",
            ingredientesSalsa: ["400g spaghetti", "500g carne molida de res o mezcla", "1 huevo", "1/2 taza pan rallado", "1/2 cebolla picada", "2 dientes de ajo", "800g tomate triturado", "Sal, pimienta, orégano, albahaca, aceite de oliva"],
            ingredientesVerduras: [],
            ingredientesVinagreta: [],
            pasos: [" Preparar albóndigas: Mezcla carne, huevo, pan rallado, cebolla, sal y pimienta. Forma albóndigas de tamaño mediano.", " Dorar: Dora las albóndigas en una sartén con aceite. Retira y reserva.", " Preparar salsa: Sofríe ajo, agrega tomate triturado, sal y hierbas. Cocina a fuego lento por 15 min.", " Cocinar en salsa: Añade las albóndigas a la salsa y cocina a fuego bajo por 10 min más.", " Finalizar: Cocina el spaghetti 'al dente' y mezcla con la salsa y las albóndigas."]
        },
        "labellaylabestia": {
            titulo: "🩶 Grey Stuff (Mousse gris)",
            color: "#2D5580",
            colorSecundario: "#f8d562",
            descripcion: "¡'Try the Grey Stuff, it's delicious!' El famoso postre de La Bella y la Bestia, suave y cremoso.",
            imagenDetalle: "IMG/bella2.0.jpg",
            ingredientesSalsa: ["200g chocolate blanco derretido", "300ml crema de leche fría", "2 cdas azúcar glas", "1 cdita esencia de vainilla", "Colorante alimentario negro o gris (opcional)"],
            ingredientesVerduras: ["Galletas tipo Oreo o de chocolate trituradas (para la base)"],
            ingredientesVinagreta: [],
            pasos: [" Base: Coloca la galleta triturada en copas o tarteletas.", " Mousse: Bate la crema de leche fría con el azúcar glas y la vainilla hasta formar picos suaves.", " Combinar: Mezcla el chocolate blanco tibio y el colorante (si lo usas) con la crema batida, haciendo movimientos envolventes.", " Enfriar: Rellena las copas con la mezcla gris y refrigera por al menos 2 horas antes de servir."]
        },
        "blancanieves": {
            titulo: "🍎 Manzana Caramelizada",
            color: "#CC0000",
            colorSecundario: "#f8d562",
            descripcion: "La manzana prohibida de Blancanieves, cubierta de un caramelo brillante y crujiente.",
            imagenDetalle: "IMG/blancanieves2.jpg",
            ingredientesSalsa: ["4 manzanas rojas pequeñas", "Palitos de madera"],
            ingredientesVerduras: ["200g azúcar", "80ml agua", "1 cdita mantequilla", "Colorante rojo (opcional)"],
            ingredientesVinagreta: [],
            pasos: [" Preparar: Lava y seca bien las manzanas. Inserta un palito de madera en cada una.", " Caramelo: En una olla pequeña, hierve azúcar y agua. Cocina a fuego medio sin revolver hasta que tome color ámbar (o usa un termómetro a 150°C). Agrega la mantequilla y el colorante.", " Bañar: Retira del fuego. Sumerge rápidamente cada manzana en el caramelo, girando para cubrir por completo.", " Enfriar: Coloca las manzanas sobre papel de horno engrasado y deja enfriar hasta que el caramelo esté duro."]
        },
        "alicia": {
            titulo: "🍰 Pastel \"Eat Me\"",
            color: "#336699",
            colorSecundario: "#FFD700",
            descripcion: "El pastel de Alicia que te hace crecer o encoger. Un bizcocho esponjoso con relleno de mermelada.",
            imagenDetalle: "IMG/aliciaenelpaisdelasmaravillas2.jpg",
            ingredientesSalsa: ["200g mantequilla a temperatura ambiente", "200g azúcar", "4 huevos", "200g harina de trigo", "1 cdita levadura en polvo"],
            ingredientesVerduras: ["Mermelada de fresa (para rellenar)", "Glaseado o azúcar glas (para decorar)"],
            ingredientesVinagreta: [],
            pasos: [" Batir: Bate la mantequilla con el azúcar hasta que esté cremoso. Añade los huevos uno por uno.", " Masa: Incorpora la harina tamizada con la levadura.", " Hornear: Vierte la mezcla en un molde y hornea 25–30 min a 180°C.", " Rellenar: Una vez frío, córtalo por la mitad y rellena con mermelada. Decora con glaseado y escribe 'CÓMEME'."]
        },
        "cenicienta": {
            titulo: "🎃 Crema de Calabaza",
            color: "#00AEEF", 
            colorSecundario: "#FF8C00", 
            descripcion: "Una sopa suave y reconfortante inspirada en la transformación de la carroza de Cenicienta.",
            imagenDetalle: "IMG/cenicienta2.jpg",
            ingredientesSalsa: ["1 kg de calabaza (calabacín, auyama)", "1 cebolla", "2 dientes de ajo", "500 ml de caldo de verduras", "100 ml de crema de leche", "Aceite de oliva, sal, pimienta"],
            ingredientesVerduras: [],
            ingredientesVinagreta: [],
            pasos: [" Preparar: Corta la calabaza en cubos.", " Sofreír: En una olla, sofríe la cebolla picada y el ajo.", " Cocinar: Añade la calabaza y el caldo. Cocina hasta que la calabaza esté blanda (unos 20–25 min).", " Licuar: Tritura la mezcla hasta obtener una crema suave. Vuelve a la olla, añade la crema de leche, calienta y sazona."]
        },
        "aladdin": {
            titulo: "🥮 Baklava",
            color: "#6A5ACD", 
            colorSecundario: "#f8d562",
            descripcion: "El dulce de Oriente Medio que se come en el mercado de Agrabah. Capas crujientes de pasta filo y nueces.",
            imagenDetalle: "IMG/aladin2.jpg",
            ingredientesSalsa: ["1 paquete de pasta filo", "200g de mantequilla derretida"],
            ingredientesVerduras: ["200g de nueces o pistachos picados", "100g azúcar", "1 cdita de canela en polvo"],
            ingredientesVinagreta: ["Para el Almíbar: 200g de azúcar, 100ml de agua, 1 cda de jugo de limón."],
            pasos: [" Relleno: Mezcla las nueces, el azúcar y la canela.", " Montaje: En un molde, alterna capas de pasta filo untada con mantequilla derretida y el relleno de nueces. Termina con 5 capas de filo.", " Hornear: Corta el baklava en porciones y hornea 30–35 min a 180°C.", " Almíbar: Hierve los ingredientes del almíbar 10 min. Vierte el almíbar caliente sobre el baklava recién sacado del horno."]
        },
        "mulan": {
            titulo: "🥟 Dumplings",
            color: "#790203", 
            colorSecundario: "#F0E68C", 
            descripcion: "Los clásicos bocados de masa rellena de Mulán, servidos al vapor o a la plancha.",
            imagenDetalle: "IMG/mulan2.jpg", 
            ingredientesSalsa: ["Para la masa (opcional): 300g harina, 160ml agua tibia"],
            ingredientesVerduras: ["300g carne de cerdo molida o pollo", "1 taza de repollo rallado", "2 cdas de salsa de soya", "1 cdita de jengibre rallado", "Cebollín picado (para el relleno)"],
            ingredientesVinagreta: [],
            pasos: [" Relleno: Mezcla todos los ingredientes del relleno.", " Montaje: Si usas masa, estírala y corta discos. Si usas tapas compradas, rellena cada disco con una cucharada de relleno y cierra, formando pliegues.", " Cocinar: Cocina al vapor o en una sartén con un poco de aceite y luego añade un chorrito de agua para que se cocinen al vapor (método Gyoza).", " Servir: Acompaña con salsa de soya y un poco de vinagre de arroz."]
        },
        "moana": {
            titulo: "🍖 Cerdo Asado Estilo Isla (Kalua Pig)",
            color: "#008080", 
            colorSecundario: "#ea9caf", 
            descripcion: "Cerdo cocinado a fuego lento, al estilo hawaiano, tierno y ahumado. ¡El mejor amigo de Pua!",
            imagenDetalle: "IMG/moana2.jpg",
            ingredientesSalsa: ["Paleta de cerdo (2–3 kg)", "Sal gruesa (sal marina o sal hawaiana)", "1 cdita de humo líquido (opcional)"],
            ingredientesVerduras: ["Hojas de plátano o papel de aluminio (para envolver)"],
            ingredientesVinagreta: [],
            pasos: [" Sazonar: Frota la paleta de cerdo con abundante sal gruesa y humo líquido (si lo usas).", " Envolver: Envuelve la carne firmemente en hojas de plátano y luego en papel de aluminio.", " Cocción lenta: Hornea a 150°C por 4–5 horas o hasta que la carne se desmenuce fácilmente.", " Servir: Desmenuza la carne y sirve con arroz y ensalada de col."]
        },
        "toystory": {
            titulo: "🍕 Pizza de Pizza Planet",
            color: "#FF4500", 
            colorSecundario: "#77c4fc", 
            descripcion: "La pizza favorita de Andy y Buzz Lightyear. Un clásico sencillo y delicioso.",
            imagenDetalle: "IMG/toystory2.0.jpg",
            ingredientesSalsa: ["Masa de pizza (comprada o casera)", "Salsa de tomate para pizza", "300g de queso mozzarella rallado"],
            ingredientesVerduras: ["Toppings a elección (pepperoni, pimentón, champiñones)"],
            ingredientesVinagreta: [],
            pasos: [" Preparar: Precalienta el horno a 220°C. Estira la masa de pizza.", " Montar: Unta la salsa de tomate, espolvorea el queso y distribuye los toppings.", " Hornear: Hornea durante 10–12 min, o hasta que el queso burbujee y los bordes estén dorados y crujientes."]
        },
        "winniethepooh": {
            titulo: "🍯 Galletas de Miel",
            color: "#FFD700", 
            colorSecundario: "#664816", 
            descripcion: "El postre ideal para acompañar la miel, el alimento favorito de Winnie the Pooh.",
            imagenDetalle: "IMG/winniethepooh2.jpg",
            ingredientesSalsa: ["200g harina", "100g mantequilla blanda", "80g azúcar", "1 huevo", "2 cdas de miel de buena calidad"],
            ingredientesVerduras: [],
            ingredientesVinagreta: [],
            pasos: [" Batir: Bate la mantequilla, el azúcar y la miel hasta integrar.", " Incorporar: Agrega el huevo, luego la harina. Mezcla hasta obtener una masa.", " Formar: Estira la masa con un rodillo y corta las galletas con moldes.", " Hornear: Hornea 10–12 min a 180°C. Deja enfriar y, si lo deseas, decora con un chorrito extra de miel."]
        },
        "aristogatos": {
            titulo: "🥞 Crêpes (Estilo Parisino)",
            color: "#C70039",
            colorSecundario: "#FFC300",
            descripcion: "Un dulce ligero y elegante, como la vida parisina de Los Aristogatos.",
            imagenDetalle: "IMG/aristogatos2.jpg",
            ingredientesSalsa: ["250g harina", "3 huevos", "500ml leche", "2 cdas de mantequilla derretida", "1 pizca de sal"],
            ingredientesVerduras: [],
            ingredientesVinagreta: [],
            pasos: [" Preparar mezcla: Mezcla la harina y la sal. En otro recipiente, bate los huevos y la leche. Agrega los líquidos a la harina y mezcla hasta no tener grumos. Añade la mantequilla.", " Reposar: Deja reposar la masa por 30 minutos.", " Cocinar: Calienta una sartén antiadherente con un poco de mantequilla. Vierte un cucharón de masa y gírala para cubrir el fondo. Cocina 1 min por lado.", " Servir: Rellena al gusto (Nutella, mermelada, crema batida)."]
        },
        "peterpan": {
            titulo: "☕ Scones",
            color: "#006400", 
            colorSecundario: "#FFD700", 
            descripcion: "El acompañamiento perfecto para el té, inspirado en las meriendas del País de Nunca Jamás.",
            imagenDetalle: "IMG/peterpan2.jpg",
            ingredientesSalsa: ["300g harina de trigo", "50g mantequilla fría en cubos", "60g azúcar", "1 cdita de levadura química", "150ml leche"],
            ingredientesVerduras: [],
            ingredientesVinagreta: [],
            pasos: [" Masa: Mezcla harina y levadura. Agrega la mantequilla fría y mezcla con los dedos hasta obtener una textura arenosa.", " Húmedo: Añade el azúcar y la leche. Mezcla rápidamente hasta formar una masa suave (no amasar en exceso).", " Cortar: Extiende la masa y corta círculos.", " Hornear: Coloca en una bandeja y hornea 12–15 min a 200°C hasta que estén dorados. Servir con mermelada y crema."]
        },
        "librodelaselva": {
            titulo: "🍌 Plátanos Glaseados",
            color: "#556B2F", 
            colorSecundario: "#F0E68C",
            descripcion: "Un dulce simple y tropical, como el festín de Baloo en El Libro de la Selva.",
            imagenDetalle: "IMG/librodelaselva2.jpg",
            ingredientesSalsa: ["4 plátanos firmes", "30g mantequilla"],
            ingredientesVerduras: ["3 cdas de miel", "1 cdita de canela en polvo"],
            ingredientesVinagreta: [],
            pasos: [" Cortar: Pela los plátanos y córtalos por la mitad a lo largo.", " Cocinar: Derrite la mantequilla en una sartén. Cocina los plátanos 2-3 minutos por cada lado hasta que estén ligeramente dorados.", " Glasear: Añade la miel y la canela. Calienta 1 minuto, bañando los plátanos con la salsa que se forma. Sirve calientes."]
        },
        "coco": {
            titulo: "💀 Pan de Muerto",
            color: "#FF5733",
            colorSecundario: "#FFC300",
            descripcion: "El pan ritual tradicional de México, clave en la celebración del Día de Muertos de Coco.",
            imagenDetalle: "IMG/coco2.jpg",
            ingredientesSalsa: ["500g harina de fuerza", "100g azúcar", "100g mantequilla", "3 huevos", "150ml leche tibia", "10g levadura fresca", "Ralladura de una naranja"],
            ingredientesVerduras: ["Glaseado de azúcar (para decorar)"],
            ingredientesVinagreta: [],
            pasos: [" Masa: Activa la levadura. Mezcla todos los ingredientes secos, agrega los húmedos y amasa hasta obtener una masa elástica. Deja levar 1 hora.", " Formar: Divide la masa. Haz una bola grande y usa el resto para formar los 'huesos' y la 'calavera' de adorno. Pega los adornos con huevo batido. Deja levar 30 min más.", " Hornear: Hornea 20–25 min a 180°C. Al salir, baña con mantequilla derretida y espolvorea con azúcar."]
        },
        "valiente": {
            titulo: "👑 Tartas Escocesas (Shortbread)",
            color: "#30475e", 
            colorSecundario: "#FFC300",
            descripcion: "Tartaletas clásicas de Escocia, que Merida disfruta, rellenas de mermelada.",
            imagenDetalle: "IMG/valiente2.jpg",
            ingredientesSalsa: ["250g harina", "125g mantequilla fría", "60g azúcar glas", "1 huevo (para pegar)"],
            ingredientesVerduras: ["Mermelada de frambuesa o grosella (para rellenar)"],
            ingredientesVinagreta: [],
            pasos: [" Masa: Mezcla harina y azúcar glas. Incorpora la mantequilla fría hasta obtener una masa arenosa. Refrigera 30 min.", " Formar: Estira la masa, corta círculos y forra moldes pequeños. Haz un agujero en la mitad de los círculos superiores (tapas).", " Rellenar: Rellena la base con mermelada, cubre con la tapa y sella los bordes.", " Hornear: Hornea 20–25 min a 180°C. Deja enfriar antes de desmoldar."]
        }
    };

    function llenarLista(ulElement, items) {
        ulElement.innerHTML = '';
        const h4Element = ulElement.previousElementSibling;
        
        if (!items || items.length === 0) {
            if (h4Element && h4Element.tagName === 'H4') {
                h4Element.style.display = 'none';
            }
            return;
        }

        if (h4Element && h4Element.tagName === 'H4') {
            h4Element.style.display = 'block';
            
            if (ulElement.id === 'lista-ingredientes-salsa') h4Element.textContent = 'Para la Salsa / Base:';
            else if (ulElement.id === 'lista-ingredientes-verduras') h4Element.textContent = 'Ingredientes Principales:';
            else if (ulElement.id === 'lista-ingredientes-vinagreta') h4Element.textContent = 'Para el Almíbar / Aderezo:';
        }
        
        items.forEach(item => {
            const li = document.createElement('li');
            li.textContent = item;
            ulElement.appendChild(li);
        });
    } 


    document.addEventListener('DOMContentLoaded', () => {

        const galeria = document.querySelector('.galeria-recetas');
        const detalle = document.getElementById('detalle-receta');
        const menu = document.getElementById('menu-recetas');
        const cerrarBtn = document.getElementById('cerrar-detalle');
        const tituloDetalle = document.getElementById('titulo-receta-detalle');
        const tabsContainer = document.querySelector('.tabs');
        const root = document.documentElement;
        const imagenDetalle = document.getElementById('imagen-detalle');
        const descripcionDetalle = document.getElementById('descripcion-detalle');
        const listaSalsa = document.getElementById('lista-ingredientes-salsa');
        const listaVerduras = document.getElementById('lista-ingredientes-verduras');
        const listaVinagreta = document.getElementById('lista-ingredientes-vinagreta');
        const listaPasos = document.getElementById('lista-pasos');
        const tabButtons = document.querySelectorAll('.tab-button');
        const tabContents = document.querySelectorAll('.tab-content');

        function mostrarReceta(receta) {
        root.style.setProperty('--color-principal', receta.color);
            
            
            detalle.style.backgroundColor = receta.color;
            
            menu.classList.add('oculto');
            detalle.classList.remove('oculto');
            
            
            
            tituloDetalle.textContent = receta.titulo;
            descripcionDetalle.textContent = receta.descripcion;
            imagenDetalle.src = receta.imagenDetalle;
            
            
            llenarLista(listaSalsa, receta.ingredientesSalsa);
            llenarLista(listaVerduras, receta.ingredientesVerduras);
            llenarLista(listaVinagreta, receta.ingredientesVinagreta);
            
            
            
            listaPasos.innerHTML = '';
            receta.pasos.forEach((paso, index) => { 
                const li = document.createElement('li');
                
                li.textContent = paso;
                listaPasos.appendChild(li);
            });

            
            tabButtons.forEach(btn => btn.classList.remove('active'));
            tabContents.forEach(content => content.classList.add('oculto'));
            
            document.querySelector('.tab-button[data-tab="ingredientes"]').classList.add('active');
            document.getElementById('tab-ingredientes').classList.remove('oculto');

        
            detalle.scrollIntoView({ behavior: 'smooth' });
        }
        
        
        galeria.addEventListener('click', (event) => {
            const tarjeta = event.target.closest('.tarjeta-receta');
            if (tarjeta) {
                const idReceta = tarjeta.dataset.pelicula;
                if (RECETAS[idReceta]) {
                    mostrarReceta(RECETAS[idReceta]);
                }
            }
        });

        cerrarBtn.addEventListener('click', () => {
            detalle.classList.add('oculto');
            menu.classList.remove('oculto');
            
            
            root.style.setProperty('--color-principal', '#104297');
            root.style.setProperty('--color-secundario', '#f8d562');
            
        
            menu.scrollIntoView({ behavior: 'smooth' });
        });

    
        tabsContainer.addEventListener('click', (event) => {
            const target = event.target.closest('.tab-button');
            if (target) {
                const tabId = target.dataset.tab;

                tabButtons.forEach(btn => btn.classList.remove('active'));
                target.classList.add('active');

                tabContents.forEach(content => content.classList.add('oculto'));
                document.getElementById(`tab-${tabId}`).classList.remove('oculto');
            }
        });

    }); 
  
