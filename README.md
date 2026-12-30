# sefa
sefa
"""Labirent üretici ve çözücü (DFS ile üretim, A* ile çözüm)."""
import argparse
import heapq
import random

DUVAR, BOS, YOL = "█", " ", "·"
YONLER = ((1, 0), (-1, 0), (0, 1), (0, -1))


def uret(genislik, yukseklik, rng, dongu_orani=0.08):
    """Derinlik öncelikli arama ile labirent üretir."""
    h, w = 2 * yukseklik + 1, 2 * genislik + 1
    izgara = [[DUVAR] * w for _ in range(h)]
    izgara[1][1] = BOS
    yigin = [(1, 1)]
    while yigin:
        r, c = yigin[-1]
        komsular = [
            (r + 2 * dr, c + 2 * dc, r + dr, c + dc)
            for dr, dc in YONLER
            if 0 < r + 2 * dr < h and 0 < c + 2 * dc < w
            and izgara[r + 2 * dr][c + 2 * dc] == DUVAR
        ]
        if not komsular:
            yigin.pop()
            continue
        nr, nc, ar, ac = rng.choice(komsular)
        izgara[ar][ac] = izgara[nr][nc] = BOS
        yigin.append((nr, nc))

    # Bazı duvarları kırarak birden fazla yol oluştur
    for r in range(1, h - 1):
        for c in range(1, w - 1):
            if (r + c) % 2 == 1 and izgara[r][c] == DUVAR and rng.random() < dongu_orani:
                izgara[r][c] = BOS
    return izgara


def coz(izgara):
    """A* algoritması ile sol üstten sağ alta en kısa yolu bulur."""
    baslangic = (1, 1)
    hedef = (len(izgara) - 2, len(izgara[0]) - 2)

    def tahmin(k):
        return abs(k[0] - hedef[0]) + abs(k[1] - hedef[1])

    kuyruk = [(tahmin(baslangic), 0, baslangic)]
    maliyet = {baslangic: 0}
    onceki = {}
    while kuyruk:
        _, g, konum = heapq.heappop(kuyruk)
        if konum == hedef:
            yol = [konum]
            while konum in onceki:
                konum = onceki[konum]
                yol.append(konum)
            return yol[::-1]
        for dr, dc in YONLER:
            yeni = (konum[0] + dr, konum[1] + dc)
            if izgara[yeni[0]][yeni[1]] == DUVAR:
                continue
            if g + 1 < maliyet.get(yeni, float("inf")):
                maliyet[yeni] = g + 1
                onceki[yeni] = konum
                heapq.heappush(kuyruk, (g + 1 + tahmin(yeni), g + 1, yeni))
    return None


def yazdir(izgara, yol=()):
    kareler = set(yol)
    for r, satir in enumerate(izgara):
        print("".join(YOL if (r, c) in kareler else h for c, h in enumerate(satir)))


def main():
    p = argparse.ArgumentParser(description="Labirent üret ve çöz")
    p.add_argument("--genislik", type=int, default=25)
    p.add_argument("--yukseklik", type=int, default=12)
    p.add_argument("--tohum", type=int, help="aynı labirenti tekrar üretmek için")
    a = p.parse_args()
    if a.genislik < 2 or a.yukseklik < 2:
        p.error("genişlik ve yükseklik en az 2 olmalı")

    izgara = uret(a.genislik, a.yukseklik, random.Random(a.tohum))
    print("Labirent:")
    yazdir(izgara)
    yol = coz(izgara)
    print(f"\nÇözüm ({len(yol) - 1} adım):")
    yazdir(izgara, yol)


if __name__ == "__main__":
    main()
