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