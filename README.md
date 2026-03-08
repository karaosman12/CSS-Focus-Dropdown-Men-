# CSS Focus Dropdown Menü

Bu proje, **JS kullanmadan**, tamamen CSS ile çalışan bir **dropdown menü sistemi** örneğidir.  
Menü, focus mantığı ve pointer-events ile kontrol edilir. `opacity` kullanılarak menü görünmez/ görünür hale getirilir ve tıklanabilirliği ayarlanır.  

---

## 📌 Özellikler

- **JS yok**: Tüm açılır kapanır mantık CSS ile yapılmıştır.
- **Focus-within mantığı**: Menü alanının içinde herhangi bir şey focus olursa menü açık kalır.
- **Pointer-events kullanımı**: Görünmez menü tıklanamaz, görünür olunca tıklanabilir.
- **Alt menü desteği**: Sonsuz alt menü yapılabilir.
- **Absolute positioning**: Menüler sayfadaki diğer elementleri etkilemez.

---

## 🖼️ Kod Yapısı

### HTML Örnek:

```html
<div class="menü-alanı" tabindex="0">
    <button class="btn">Menü</button>
    <ul class="üst-ul">
        <li>
            <a href="#">Kategori 1</a>
            <ul class="alt-ul">
                <li><a href="#">Alt 1</a></li>
                <li><a href="#">Alt 2</a></li>
            </ul>
        </li>
        <li>
            <a href="#">Kategori 2</a>
        </li>
    </ul>
</div>