<template>
    <nav class="navbar navbar-expand-lg navbar-light">
        <div class="container-fluid">
            <NuxtLink to="/" class="navbar-brand">EasyGoInvoice</NuxtLink>

            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <NuxtLink to="/" class="nav-link">Home</NuxtLink>
                    </li>
                    <li class="nav-item">
                        <NuxtLink to="#" class="nav-link">About</NuxtLink>
                    </li>
                    <li class="nav-item">
                        <NuxtLink to="#" class="nav-link">Contact</NuxtLink>
                    </li>
                </ul>
            </div>
        </div>
    </nav>
</template>

<style scoped>
.navbar {
    background-color: #DDD;
    padding: 16px 40px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
    z-index: 1000;
    position: sticky;
    top: 0;
}

.navbar-brand {
    color: #2A4759;
    font-size: 28px;
    font-weight: 800 !important;
}

.navbar-nav {
    gap: 32px;
}

.nav-link {
    color: #2a4759c1;
    font-size: 18px;
    font-weight: 600;
}

.nav-link:hover {
    color: #2A4759;
}

:deep(.router-link-active) {
    color: #2A4759;
    font-weight: 700;
}

.navbar-toggler {
  border: none;
}

.navbar-toggler:focus {
  box-shadow: none;
}

@media (max-width: 576px) {
  .navbar {
    padding: 12px 16px;
  }

  .navbar-brand {
    font-size: 22px;
  }

  .nav-link {
    font-size: 16px;
  }
}

</style>