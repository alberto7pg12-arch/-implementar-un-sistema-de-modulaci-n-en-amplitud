# -implementar-un-sistema-de-modulaci-n-en-amplitud
Matlab
%% =====================================================================
% 1. DEFINICIÓN DE LA SEÑAL DE ENTRADA
% =====================================================================
clear; clc; close all;

fs = 20000;          % Frecuencia de muestreo (Hz)
duracion = 0.05;     % Duración de la señal en segundos (50 ms)
t = 0:(1/fs):(duracion - 1/fs);

fm = 100;            % Frecuencia del mensaje de baja frecuencia (Hz)
Am = 1.0;            % Amplitud pico del mensaje
mensaje = Am * sin(2 * pi * fm * t);

% Normalización del mensaje para controlar el índice de modulación
mensaje_norm = mensaje / max(abs(mensaje));

%% =====================================================================
% 2. IMPLEMENTACIÓN DE LA MODULACIÓN
% =====================================================================
fc = 2000;           % Frecuencia de la portadora de alta frecuencia (Hz)
Ac = 2.0;            % Amplitud de la portadora
mu = 0.8;            % Índice de modulación (0 < mu <= 1 evita sobremodulación)

portadora = Ac * cos(2 * pi * fc * t);
senial_am = Ac * (1 + mu * mensaje_norm) .* cos(2 * pi * fc * t);

% Función local para calcular el espectro unilateral de magnitud (FFT)
[freqs_m, esp_m]   = calcular_espectro(mensaje, fs);
[freqs_am, esp_am] = calcular_espectro(senial_am, fs);

%% =====================================================================
% 3. VISUALIZACIÓN DE LA SEÑAL MODULADA (TIEMPO Y FRECUENCIA)
% =====================================================================
figure('Name', 'Sistema de Modulación en Amplitud (AM)', 'NumberTitle', 'off', 'Position', [100, 100, 1000, 680]);

subplot(2, 2, 1);
plot(t * 1000, mensaje, 'LineWidth', 1.4);
title('Señal de entrada (Mensaje - Tiempo)');
xlabel('Tiempo (ms)');
ylabel('Amplitud (V)');
grid on;

subplot(2, 2, 2);
plot(freqs_m, esp_m, 'LineWidth', 1.4);
xlim([0, 3000]);
title('Espectro de la señal de entrada (Frecuencia)');
xlabel('Frecuencia (Hz)');
ylabel('Magnitud');
grid on;

subplot(2, 2, 3);
plot(t * 1000, senial_am, 'LineWidth', 1.2);
title(sprintf('Señal modulada AM (\\mu = %.2f) - Tiempo', mu));
xlabel('Tiempo (ms)');
ylabel('Amplitud (V)');
grid on;

subplot(2, 2, 4);
plot(freqs_am, esp_am, 'LineWidth', 1.2);
xlim([0, 4000]);
title('Espectro de la señal AM (Frecuencia)');
xlabel('Frecuencia (Hz)');
ylabel('Magnitud');
grid on;

%% =====================================================================
% 4. ANÁLISIS DE RUIDO, ATENUACIÓN Y DISTORSIÓN
% =====================================================================
% Escenario A: Atenuación en el canal (pérdida de amplitud del 60%)
atenuacion = 0.4;
senial_atenuada = atenuacion * senial_am;

% Escenario B: Ruido blanco gaussiano (AWGN) sobre la señal atenuada
rng(42); % Semilla reproducible
sigma_ruido = 0.35;
ruido = sigma_ruido * randn(size(t));
senial_ruidosa = senial_atenuada + ruido;

% Escenario C: Distorsión por sobremodulación (mu = 1.4) y no linealidad suave
mu_sobre = 1.4;
senial_sobremodulada = Ac * (1 + mu_sobre * mensaje_norm) .* cos(2 * pi * fc * t);
senial_distorsionada = tanh(0.8 * senial_sobremodulada);

[freqs_ruido, esp_ruido] = calcular_espectro(senial_ruidosa, fs);
[freqs_dist, esp_dist]   = calcular_espectro(senial_distorsionada, fs);

figure('Name', 'Evaluación en Canal: Atenuación, Ruido y Distorsión', 'NumberTitle', 'off', 'Position', [150, 120, 1000, 680]);

subplot(2, 2, 1);
plot(t * 1000, senial_ruidosa, 'LineWidth', 1.1);
hold on;
plot(t * 1000, senial_atenuada, '--k', 'LineWidth', 1.2);
hold off;
title('Efecto de atenuación (0.4x) y ruido AWGN');
xlabel('Tiempo (ms)');
ylabel('Amplitud (V)');
legend('Atenuada + Ruido', 'Solo atenuada', 'Location', 'northeast');
grid on;

subplot(2, 2, 2);
plot(freqs_ruido, esp_ruido, 'LineWidth', 1.2);
xlim([0, 5000]);
title('Espectro con atenuación y ruido');
xlabel('Frecuencia (Hz)');
ylabel('Magnitud');
grid on;

subplot(2, 2, 3);
plot(t * 1000, senial_distorsionada, 'LineWidth', 1.2);
title(sprintf('Distorsión por sobremodulación (\\mu = %.2f) + tanh', mu_sobre));
xlabel('Tiempo (ms)');
ylabel('Amplitud (V)');
grid on;

subplot(2, 2, 4);
plot(freqs_dist, esp_dist, 'LineWidth', 1.2);
xlim([0, 7000]);
title('Espectro distorsionado (nuevas componentes)');
xlabel('Frecuencia (Hz)');
ylabel('Magnitud');
grid on;

%% =====================================================================
% FUNCIÓN AUXILIAR DE ESPECTRO (FFT UNILATERAL)
% =====================================================================
function [freqs, espectro] = calcular_espectro(senial, fs)
    N = length(senial);
    Y = fft(senial);
    % Mitad del espectro para señales reales
    num_unicos = floor(N / 2) + 1;
    freqs = (0:(num_unicos - 1)) * (fs / N);
    espectro = abs(Y(1:num_unicos)) / (N / 2);
    % Ajuste para componente DC (f = 0) y Nyquist si N es par
    espectro(1) = espectro(1) / 2;
    if mod(N, 2) == 0
        espectro(end) = espectro(end) / 2;
    end
end
Implementación y análisis de un sistema de modulación en amplitud
