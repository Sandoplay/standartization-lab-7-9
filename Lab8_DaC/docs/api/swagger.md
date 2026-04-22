# Інтерактивна API Документація (Swagger)

Нижче наведено інтерактивний контракт нашого API. Ви можете тестувати запити прямо звідси.

<!-- Підключаємо стилі Swagger -->
<link rel="stylesheet" href="https://unpkg.com/swagger-ui-dist@5.11.0/swagger-ui.css" />

<!-- Контейнер для Swagger -->
<div id="swagger-ui"></div>

<!-- Підключаємо скрипти Swagger -->
<script src="https://unpkg.com/swagger-ui-dist@5.11.0/swagger-ui-bundle.js" crossorigin></script>

<script>
  window.onload = () => {
    window.ui = SwaggerUIBundle({
      url: '../openapi.yaml',
      dom_id: '#swagger-ui',
      deepLinking: true,
      presets: [
        SwaggerUIBundle.presets.apis,
        SwaggerUIBundle.SwaggerUIStandalonePreset
      ],
    });
  };
</script>

<style>
  /* Ховаємо зайвий відступ MkDocs, щоб Swagger виглядав органічно */
  .md-content__inner {
    max-width: 100% !important;
  }
</style>