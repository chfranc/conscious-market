# Mercado Consciente

Marketplace estático para tiendas de Instagram de productos naturales y conscientes:
utensilios de cobre, hongos funcionales, filtros de agua, orgonita, alimentos
agroecológicos y más.

**Cómo funciona:** el comprador arma su pedido en la web y este sale por **WhatsApp
directo a cada vendedor**, que coordina pago y entrega como ya lo hace por IG. Sin
backend, sin comisiones, sin cuentas: una página estática y un JSON.

## Sumar una tienda

Editá [`docs/vendors.json`](docs/vendors.json) y agregá un bloque:

```json
{
  "id": "mi-tienda",
  "name": "Mi Tienda",
  "ig": "mi.tienda",
  "whatsapp": "549XXXXXXXXXX",
  "category": "cobre | hongos | agua | energia | organico | otros",
  "location": "Ciudad",
  "bio": "Una línea sobre la tienda.",
  "payment_link": "https://mpago.la/... (opcional)",
  "products": [
    { "name": "Producto", "price": 10000, "emoji": "🌿", "desc": "Descripción corta." }
  ]
}
```

Commit → el sitio se actualiza solo (GitHub Pages sirve `docs/`).

## Correr local

```bash
cd docs && python3 -m http.server 8000   # → localhost:8000
```

## Notas

- Las tiendas del JSON actual son **datos de ejemplo** (handles `.demo`).
- Cada vendedor es responsable de sus productos, precios, envíos y pagos.
- Carrito en localStorage; pedidos agrupados por vendedor (cada tienda recibe su propio WhatsApp).

MIT.
