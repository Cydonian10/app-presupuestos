# API

cd ApiPresupuestos
git add .
git commit -m "Agregar CRUD de tareas"
git push

# Frontend

cd ../front-presupuestos
git add .
git commit -m "Mejorar navegación responsive"
git push

# Repositorio principal

cd ..
git add ApiPresupuestos front-presupuestos compose.yaml .gitmodules
git commit -m "Actualizar API y frontend"
git push

## Clonar

git clone --recurse-submodules git@github.com:Cydonian10/app-presupuestos.git

## Actualizar

git submodule update --remote --recursive

## Desarrollo

git submodule foreach 'git switch main'
git submodule foreach 'git pull origin main'

## Git pull

git pull
git submodule update --init --recursive