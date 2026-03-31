🌀 Golden Section Search Optimization

Single-variable optimization for finding minima and maxima — Python & Matplotlib

📌 Overview

This project demonstrates optimization using the Golden Section Search method on two different functions. The search interval is iteratively reduced, and the process is visualized step by step using matplotlib.

Golden Section Search is a derivative-free optimization technique, making it especially useful when the function is complex, noisy, or not differentiable.

🧮 Problems

🔺 Problem 1 — Maximum Search
f(x) = x³ · e^(−2x) · sin(πx)
Feature	Value
📍 Interval	[0, 1]
🎯 Objective	Maximum
📏 Tolerance	δ = 0.05

🔻 Problem 2 — Minimum Search
f(x) = ½(x − 1/x)² + ln(1 + x²) − √x · cos(x)
Feature	Value
📍 Interval	[1, 5]
🎯 Objective	Minimum
📏 Tolerance	δ = 0.05
📐 Mathematical Background

Golden ratio constant:

t = 1 / φ = 2 / (1 + √5) ≈ 0.6180

Interior points:

x₁ = b − (b − a) · t
x₂ = a + (b − a) · t

Decision rule:

f(x₁) < f(x₂)  →  a = x₁
f(x₁) ≥ f(x₂)  →  b = x₂

Each iteration reduces the interval by approximately 38.2%, ensuring efficient convergence.

📊 Visualization

At each iteration, the algorithm visualizes:

The function curve
Current interval boundaries (a and b)
Vertical projection lines

This helps to better understand how the algorithm converges to the optimum point.

✅ Advantages
Does not require derivatives
Guaranteed convergence
Efficient interval reduction
Simple to implement
Predictable number of iterations

⚠️ Limitations
Works only for single-variable functions
Requires a unimodal function (single peak or valley)
Initial interval must be known
Not suitable for multivariable optimization

📌 Applications
Machine learning optimization
Engineering problems
Numerical analysis
Economic modeling

🌀 Altın Oran Optimizasyon Yöntemi

Tek değişkenli fonksiyonlarda maksimum ve minimum arama — Python & Matplotlib

📌 Genel Bakış

Bu proje, Altın Oran Yöntemi (Golden Section Search) kullanarak iki farklı fonksiyon üzerinde optimizasyon yapmaktadır. Arama aralığı her iterasyonda daraltılır ve süreç matplotlib ile adım adım görselleştirilir.

Golden Section Search, türev gerektirmeyen bir optimizasyon yöntemidir. Bu nedenle özellikle türev alınamayan, karmaşık veya gürültülü fonksiyonlarda oldukça etkilidir.

🧮 Problemler

🔺 Problem 1 — Maksimum Arama
f(x) = x³ · e^(−2x) · sin(πx)
Özellik	Değer
📍 Aralık	[0, 1]
🎯 Amaç	Maksimum
📏 Hassasiyet	δ = 0.05

🔻 Problem 2 — Minimum Arama
f(x) = ½(x − 1/x)² + ln(1 + x²) − √x · cos(x)
Özellik	Değer
📍 Aralık	[1, 5]
🎯 Amaç	Minimum
📏 Hassasiyet	δ = 0.05
📐 Matematiksel Temel

Altın oran sabiti:

t = 1 / φ = 2 / (1 + √5) ≈ 0.6180

İç noktalar:

x₁ = b − (b − a) · t
x₂ = a + (b − a) · t

Karar kuralı:

f(x₁) < f(x₂)  →  a = x₁
f(x₁) ≥ f(x₂)  →  b = x₂

Her iterasyonda aralık yaklaşık %38.2 oranında küçülür ve bu sayede algoritma hızlı bir şekilde yakınsar.

📊 Görselleştirme

Her iterasyonda algoritma:

Fonksiyon eğrisini
Güncel aralık sınırlarını (a ve b)
Dikey izdüşüm çizgilerini

görselleştirir. Bu sayede algoritmanın nasıl yakınsadığı açıkça gözlemlenebilir.

✅ Avantajlar
Türev gerektirmez
Garantili yakınsama sağlar
Verimli aralık daraltma yapar
Uygulaması basittir
İterasyon sayısı öngörülebilirdir

⚠️ Sınırlılıklar
Sadece tek değişkenli fonksiyonlarda çalışır
Fonksiyonun tek tepe veya çukura sahip olması gerekir
Başlangıç aralığı bilinmelidir
Çok değişkenli problemler için uygun değildir

📌 Kullanım Alanları
Makine öğrenmesi optimizasyonu
Mühendislik problemleri
Sayısal analiz
Ekonomik modelleme
