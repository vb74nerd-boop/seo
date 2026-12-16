#!/usr/bin/env bash set -euo pipefail

# ==============================================================================

# SEOCONSOLE — Script di Deploy Guidato (Vercel + GitHub)

# Uso:

# ./deploy-seoconsole.sh              # Controllo + Dry-run + Deploy Vercel prod

# ./deploy-seoconsole.sh --preview    # Deploy in anteprima (preview)

# ./deploy-seoconsole.sh --git "msg"  # Commit e push su GitHub + deploy Vercel

# ==============================================================================

MODE="prod" COMMIT_MSG=""

while \[\[ \$# -gt 0 \]\]; do case "\$1" in --preview) MODE="preview" shift ;; --git) MODE="git-prod" COMMIT_MSG="\${2:-chore(seoconsole): update dashboard and config}" shift 2 ;; \*) shift ;; esac done

echo "==========================================" echo "SEOCONSOLE — Controllo Prerequisiti Deploy" echo "==========================================" echo "Cartella corrente: \$(pwd)"

REQUIRED_FILES=("index.html" "vercel.json") for f in "\${REQUIRED_FILES\[@\]}"; do if \[\[ ! -f "\$f" \]\]; then echo "ERRORE: File mancante nella cartella corrente: \$f" echo "Assicurati di aver eseguito 'cd' nella cartella del progetto SEOCONSOLE." exit 1 fi echo "✓ Trovato: \$f" done

# Valida sintassi JSON di vercel.json e package.json (se presente)

if command -v node >/dev/null 2>&1; then node -e 'JSON.parse(require("fs").readFileSync("vercel.json", "utf8")); console.log("✓ vercel.json valido");' if \[\[ -f "package.json" \]\]; then node -e 'JSON.parse(require("fs").readFileSync("package.json", "utf8")); console.log("✓ package.json valido");' fi fi

# Opzionale: commit e push su GitHub se richiesto con --git

if \[\[ "\$MODE" == "git-prod" \]\]; then if ! command -v git >/dev/null 2>&1; then echo "ERRORE: git non trovato nel PATH." exit 1 fi if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then echo "" echo "=== Aggiornamento Repository GitHub ===" git add . if git diff --staged --quiet; then echo "Nessuna modifica da committare." else git commit -m "\$COMMIT_MSG" git push echo "✓ Push completato su GitHub." fi else echo "AVVISO: Cartella non inizializzata come repo Git; salto commit/push." fi fi

echo "" echo "=== Controllo Vercel CLI ===" if ! command -v vercel >/dev/null 2>&1; then echo "Vercel CLI non trovata. Installazione tramite npm..." npm install -g vercel@latest fi vercel --version

SCOPE_ARGS=() if \[\[ -f ".vercel/project.json" \]\]; then echo "✓ Configurazione .vercel/project.json rilevata." else SCOPE_ARGS=(--scope gb-personal) echo "Collego il progetto a Vercel (--scope gb-personal)..." vercel link "\${SCOPE_ARGS\[@\]}" fi

echo "" echo "=== Dry-Run di Verifica ===" vercel deploy --dry "\${SCOPE_ARGS\[@\]}"

echo "" if \[\[ "\$MODE" == "preview" \]\]; then echo "=== Pubblicazione Anteprima Vercel ===" vercel "\${SCOPE_ARGS\[@\]}" else echo "=== Pubblicazione Produzione Vercel ===" vercel --prod "\${SCOPE_ARGS\[@\]}" fi

echo "" echo "==========================================" echo "✓ Deploy SEOCONSOLE completato con successo!" echo "=========================================="