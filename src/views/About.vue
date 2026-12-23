<template>
  <main class="about">
    <section class="about__hero">
      <h1>Sobre nosotros</h1>
      <p> PLASIST (Plataforma de Asistencia Humanitaria de Venezuela) nace con el propósito de promover la solidaridad, la cooperación y el compromiso social con los venezolanos que atraviesan situaciones de vulnerabilidad.
Creemos en la dignidad humana, el respeto a los derechos humanos y la responsabilidad colectiva de construir una sociedad más justa.
Nuestra misión es fomentar iniciativas de asistencia humanitaria, conectar voluntades y promover la participación de personas, organizaciones y comunidades comprometidas con el bienestar de los venezolanos, tanto dentro como fuera del país.
Aspiramos a construir una red de solidaridad sin fronteras, guiada por la transparencia, la empatía y el compromiso con quienes más lo necesitan.
      </p>
    </section>

    <section class="about__content">
      <div>
        <h2>Nuestra misión</h2>
        <p>
          Facilitar el acceso a información confiable y actualizada para ayudar a
          las personas a encontrar oportunidades y asistencia de forma sencilla.
        </p>
      </div>

      <div>
        <h2>Nuestros valores</h2>
        <ul>
          <li>Accesibilidad</li>
          <li>Confianza</li>
          <li>Solidaridad</li>
          <li>Comunidad</li>
        </ul>
      </div>
    </section>
  </main>
</template>

<style scoped>
.about {
  max-width: 960px;
  margin: 0 auto;
  padding: 3rem 1.5rem;
  color: #1f2937;
}

.about__hero {
  margin-bottom: 2.5rem;
  text-align: center;
}

.about__hero h1 {
  margin-bottom: 1rem;
  font-size: 2.25rem;
}

.about__hero p {
  max-width: 680px;
  margin: 0 auto;
  color: #4b5563;
  line-height: 1.7;
  
}

.about__content {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 2rem;
}

.about__content div {
  padding: 1.5rem;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
}

.about__content h2 {
  margin-bottom: 0.75rem;
}

.about__content p,
.about__content li {
  color: #4b5563;
  line-height: 1.6;
}

.about__content ul {
  padding-left: 1.25rem;
}

@media (max-width: 640px) {
  .about__content {
    grid-template-columns: 1fr;
  }
}
</style>
