# FRC otonom test tezgâhı

WPILib Java (command-based) otonom kodunu tarayıcıda okuyup 3D sahada oynatan simülatör.

**Site:** https://darthdurum.github.io/frc-otonom-test/

## Ne yapar

- `Autos.java` ve `Constants.java` dosyalarını okur, `Commands.sequence(...)` içindeki komutları zaman çizelgesine çevirir.
- Tank şasili, kollu robotu 3D sahada hareket ettirir (Three.js).
- O an çalışan komutun satırlarını kodda işaretler, biten satırlara ✓ koyar, kullanılan sabitleri `Constants.java` sekmesinde gösterir.
- Kol açısı grafiği, motor güçleri, konum ve yön telemetrisi gösterir.
- Robot duvara çarparsa uyarır. Başlangıç noktasını otonom sahaya sığacak şekilde otomatik seçer.

## Tanıdığı komutlar

`driveForSeconds`, `armMove`, `ArmMoveCommand`, `stopCommand().withTimeout`, `Commands.waitSeconds`,
`tankDrive` / `arcadeDrive` + `withTimeout`, `climbCommand`, `reverseCommand`, `manualMoveCommand`,
`Commands.sequence / parallel / deadline / race`.

Java'yı gerçekten çalıştırmaz; kodun kalıplarını okur. Tanımadığı komutu uyarı olarak gösterip atlar.

## Varsayımlar

Şasi hızı (tam güçte 4 m/s) ve yerinde dönüş hızı (250°/s) tahmindir. Gerçek robotta ölçüp
"Robot ve saha" panelinden girilmelidir.

## Çalıştırma

Tek dosya: `index.html`. Herhangi bir tarayıcıda açılır, kurulum gerekmez.
