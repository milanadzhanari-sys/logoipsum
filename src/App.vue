<template>
    <header class="header">
        <div class="header__container">
            <nav class="header__nav">
                <img src="@/assets/logoipsum.png" alt="logo">
                <ul class="header__list">
                    <li class="header__list-item">
                        <router-link class="header__list-link active" to="/">Home</router-link>
                    </li>
                    <li class="header__list-item">
                        <router-link class="header__list-link" to="/">Features</router-link>
                    </li>
                    <li class="header__list-item">
                        <router-link class="header__list-link"to="/">Picing</router-link>
                    </li>
                    <li class="header__list-item">
                        <router-link class="header__list-link"to="/">Blog</router-link>
                    </li>
                </ul>
                <router-link to="/" class="header__button">Get Started</router-link>
            </nav>
        </div>
    </header>
    <main>
            <section class="hero">
            <div class="hero__container">
                <div class="hero__contant">
                    <div class="hero__text">
                    <h1 class="hero__title">
                        Grow your subscription business
                    </h1>
                    <p class="hero__desc">
                    Outcome-centered products that reduce churn, optimize pricing, and grow your subscription business end-to-end.
                    </p>
                    </div>
                    <div class="hero__buttons">
                     <router-link to="/" class="hero__button">Get Started</router-link>
                     <a href="#companies" class="hero__scroll">
                        <img src="@/assets/arrown-down.png" alt="arrown-down" class="hero__image-scroll">
                     </a>
                    </div>
                </div>
                <img src="@/assets/hero-image.png" alt="hero-image" class="hero__image">
            </div>
            </section>
            <section class="companies" id="companies">
                <div class="companies__container">
                    <ul class="companies__list">
                        <li class="companies__company">
                            <img class="companies__company-logo" src="@/assets/1.png" alt="1">
                        </li>
                       <li class="companies__company">
                            <img class="companies__company-logo" src="@/assets/2.png" alt="1">
                        </li>
                        <li class="companies__company">
                            <img class="companies__company-logo" src="@/assets/3.png" alt="1">
                        </li>
                        <li class="companies__company">
                            <img class="companies__company-logo" src="@/assets/4.png" alt="1">
                        </li>
                        <li class="companies__company">
                            <img class="companies__company-logo" src="@/assets/5.png" alt="1">
                        </li>
                    </ul>
                </div>
            </section>
            <section class="features">
                <div class="features__container">
                    <div class="feature">
                        <img src="@/assets/subscription.png" alt="subsc" class="feature__image">
                        <div class="feature__content">
                            <h3 class="feature__title">
                                Subscription index
                            </h3>
                            <p class="feature__desc">
                                A daily dataset to keep you up to date on subscription market trends and what's happening in your vertical.
                            </p>
                            <router-link to="/" class="feature__link">Learn more</router-link>
                        </div>
                    </div>
                    <div class="feature">
                        <div class="feature__content">
                            <h3 class="feature__title">
                                In-depth metrics
                            </h3>
                            <p class="feature__desc">
                                Accurate, real-time reporting at your fingertips. Getting data has never been easier.
                            </p>
                            <router-link to="/" class="feature__link">Learn more</router-link>
                        </div>
                        <img src="@/assets/metriks.png" alt="metriks" class="feature__image">
                    </div>
                </div>
            </section>
            <section class="mini-features">
            <div class="mini-features__container">
                <div class="mini-feature">
                    <header class="mini-feature__header">
                        <img class="mini-feature__image" src="@/assets/bank-card.png" alt="">
                        <h4 class="mini-feature__title">Benchmarks</h4>
                    </header>
                    <p class="mini-feature__desc">See how you stack up against comparable companies in similar stages.
                    </p>
                </div>
                <div class="mini-feature">
                    <header class="mini-feature__header">
                        <img class="mini-feature__image" src="@/assets/calculator.png" alt="">
                        <h4 class="mini-feature__title">Pricing Audit</h4>
                    </header>
                    <p class="mini-feature__desc">Benchmark the health of your monetization and pricing strategy.</p>
                </div>
                <div class="mini-feature">
                    <header class="mini-feature__header">
                        <img class="mini-feature__image" src="@/assets/camera.png" alt="">
                        <h4 class="mini-feature__title">Retention Audit</h4>
                    </header>
                    <p class="mini-feature__desc">Audit where revenue leakage exists and where you can increase
                        retention.</p>
                </div>
            </div>
        </section>
        <section class="subscription">
            <div class="subscription__container">
                <header class="subscription__header">
                        <div class="subscription__title">
                            <h2>Get the right plan for <br/> future product.</h2>
                        </div>
                        <div class="subscription__tabs">
                            <button class="subscription__tab active">
                                Yearly
                            </button>
                            <button class="subscription__tab">
                                Monthly
                            </button>
                        </div>
                </header>
                <div class="subscription__plans">
                    <div class="subscription__plan">
                        <p class="subscription__plan-title">
                            Starter
                        </p>
                        <h2 class="subscription__plan-price">
                            Free
                        </h2>
                        <p class="subscription__plan-features">
                            1 Website <br/>
                            5 GB Hosting <br/>
                            Limited Support
                        </p>
                        <a href="/" class="subscription__plan-button">
                            Get Started
                        </a>
                    </div>
                    <div class="subscription__plan active">
                        <p class="subscription__plan-title">
                            Premium
                        </p>
                        <h2 class="subscription__plan-price">
                            $29<span>/month</span>
                        </h2>
                        <p class="subscription__plan-features">
                            10 Website <br/>
                            15 GB Hosting <br/>
                            Premium Support
                        </p>
                        <a href="/" class="subscription__plan-button">
                            Get Started
                        </a>
                    </div>
                    <div class="subscription__plan">
                        <p class="subscription__plan-title">
                            Enterprise
                        </p>
                        <h2 class="subscription__plan-price">
                            $49<span>/month</span>
                        </h2>
                        <p class="subscription__plan-features">
                            Unlimited Website <br/>
                            50 GB Hosting <br/>
                            Premium Support
                        </p>
                        <a href="/" class="subscription__plan-button">
                            Get Started
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>
</template>
