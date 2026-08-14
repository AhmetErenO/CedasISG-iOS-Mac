# Cedas ISG - iOS Mac Build

Bu repo, Unity tarafinda hazirlanmis Xcode projesidir. MacBook'ta Unity kurman
gerekmez.

## Yapilacaklar

1. Sag taraftaki **Releases** bolumunden `CedasISG-iOS-Mac.zip` dosyasini indir
   ve ZIP'i ac.
2. Cikan `iOS/Unity-iPhone.xcodeproj` dosyasini Xcode ile ac.
3. Xcode'da `Unity-iPhone > Signing & Capabilities` bolumune gir; `Team`
   alanindan Apple hesabini sec ve `Automatically manage signing` acik olsun.
4. iPhone'u Mac'e bagla, Xcode'un ust kisminda telefonu sec ve Run tusuna bas.
5. TestFlight icin `Any iOS Device (arm64)` secip `Product > Archive` kullan.

Varsayilan bundle ID: `com.cedas.isgtraining`

Bu klasorun tamami gereklidir; `Data`, `Libraries`, `Frameworks` ve
`Il2CppOutputProject` klasorlerini silme.
