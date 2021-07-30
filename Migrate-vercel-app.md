Setup redirection from https://stockfish-nnue-js.vercel.app to https://stockfish-nnue-wasm.vercel.app

```
# Prepare empty directory
$ mkdir -p tmp
$ cd tmp

# Link old project
$ npx vercel link
... interactively choose "stockfish-nnue-js" ...

# Write redirection rule
$ cat > vercel.json <<EOF 
{
  "builds": [{ "src": "**/*", "use": "@vercel/static" }],
  "redirects": [
    {
      "source": "/(.*)",
      "destination": "https://stockfish-nnue-wasm.vercel.app"
    }
  ]
}
EOF

# Deploy
$ npx vercel deploy --prod
```