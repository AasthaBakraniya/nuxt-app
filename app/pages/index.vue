<script setup lang="ts">
import Navbar from '~/components/Navbar.vue';

</script>

<template>

    <Navbar />

    <section class="hero-section bg-second">
        <h2 class="text-center hero-title">Create Professional Invoices in Seconds</h2>
        <p class="text-center hero-subtitle">Free invoicing tool for freelancers and small businesses. No signup
            required. No credit
            card needed. Just create and send.</p>
        <div class="text-center">
            <button class="btn create-btn btn-primary">Create Invoice Free</button>
            <button class="btn works-btn btn-secondary">See How It Works</button>
        </div>
        <div class="text-center feature">
            <div> <span><i class="bi bi-check-circle"></i></span> 100% free</div>
            <div> <span><i class="bi bi-check-circle"></i></span> No Signup Required</div>
            <div> <span><i class="bi bi-check-circle"></i></span> Privacy-First</div>
            <div> <span><i class="bi bi-check-circle"></i></span> Unlimited Invoices</div>
        </div>
    </section>

    <section class="pro-section bg-main">
        <h2 class="text-center pro-title">Everything You Need to Invoice Like a Pro</h2>
        <p class="text-center pro-subtitle">All the features you need, none of the complexity. Start invoicing in
            minutes, not hours.
        </p>
        <div class="container mt-5">
            <div class="row g-4">

                <div class="col-md-4">
                    <div class="feature-card card-hover">
                        <div class="icon-box">
                            <i class="bi bi-lightning-charge"></i>
                        </div>
                        <h5>Lightning Fast</h5>
                        <p>Create and send professional invoices in seconds. No waiting, no delays, just instant
                            results.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="feature-card card-hover">
                        <div class="icon-box">
                            <i class="bi bi-shield-check"></i>
                        </div>
                        <h5>Privacy</h5>
                        <p>Your sensitive business data never leaves your device. No cloud storage, no server logs, just
                            complete privacy.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="feature-card card-hover">
                        <div class="icon-box">
                            <i class="bi bi-file-earmark-text"></i>
                        </div>
                        <h5>Multiple Document Types</h5>
                        <p>Create invoices, quotes, purchase orders, and credit notes all from one simple interface.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="feature-card card-hover">
                        <div class="icon-box">
                            <i class="bi bi-currency-exchange"></i>
                        </div>
                        <h5>Multi-Currency Support</h5>
                        <p>Invoice clients in USD, EUR, or INR. Perfect for freelancers and businesses working globally.
                        </p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="feature-card card-hover">
                        <div class="icon-box">
                            <i class="bi bi-phone"></i>
                        </div>
                        <h5>Works Everywhere</h5>
                        <p>Fully responsive design. Create invoices on your laptop, tablet, or phone seamlessly.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="feature-card card-hover">
                        <div class="icon-box">
                            <i class="bi bi-gift"></i>
                        </div>
                        <h5>Truly Free, Always</h5>
                        <p>No credit cards, no trials, no "upgrade to pro" prompts. What you see is what you get, and
                            it's all free.</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <section class="steps-section bg-second">
        <h2 class="text-center steps-title">Get Started in Minutes</h2>
        <p class="text-center steps-subtitle">
            Creating your first invoice is as simple as filling out a form.
            No tutorials needed, no complicated setup.
        </p>
        <div class="container">
            <div class="row text-center">

                <div class="col-md-4 step-card card-hover">
                    <div class="step-circle">1</div>
                    <h5>Fill in the Form</h5>
                    <p>
                        Enter your business and client information.
                        Everything auto-saves as you type.
                    </p>
                </div>

                <div class="col-md-4 step-card card-hover">
                    <div class="step-circle">2</div>
                    <h5>Add Your Services</h5>
                    <p>
                        List what you're billing for. Our calculator handles the math.
                    </p>
                </div>

                <div class="col-md-4 step-card card-hover">
                    <div class="step-circle">3</div>
                    <h5>Send & Get Paid</h5>
                    <p>
                        Download or send via email. Get paid faster.
                    </p>
                </div>

            </div>

            <div class="text-center mt-4">
                <NuxtLink to="#" class="steps-link">View Detailed Guide <i class="bi bi-arrow-right"></i></NuxtLink>
            </div>
        </div>
    </section>

    <section class="documents-section bg-main">
        <h2 class="text-center documents-title">All Your Business Documents in One Place</h2>
        <p class="text-center documents-subtitle">
            Create professional documents for every business need, all with the same simple interface.
        </p>
        <div class="container">
            <div class="row g-4 justify-content-center">
                <div class="col-md-3">
                    <div class="document-card card-hover">
                        <div class="doc-icon">
                            <i class="bi bi-file-earmark-text"></i>
                        </div>
                        <h5>Invoice</h5>
                        <p>Bill clients for completed work</p>
                    </div>
                </div>
                <div class="col-md-3">
                    <div class="document-card card-hover">
                        <div class="doc-icon">
                            <i class="bi bi-file-earmark"></i>
                        </div>
                        <h5>Quote</h5>
                        <p>Send estimates to prospects</p>
                    </div>
                </div>
                <div class="col-md-3">
                    <div class="document-card card-hover">
                        <div class="doc-icon">
                            <i class="bi bi-cart"></i>
                        </div>
                        <h5>Purchase Order</h5>
                        <p>Order from suppliers</p>
                    </div>
                </div>
                <div class="col-md-3">
                    <div class="document-card card-hover">
                        <div class="doc-icon">
                            <i class="bi bi-arrow-counterclockwise"></i>
                        </div>
                        <h5>Credit Note</h5>
                        <p>Handle refunds and adjustments</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="templates-section bg-second">
        <div class="container">
            <div class="templates-header text-center">
                <h2 class="templates-title">Ready-to-Use Templates</h2>
                <p class="templates-subtitle">
                    Get started quickly with pre-filled templates. Click any template to
                    customize and create your document.
                </p>
            </div>
            <div class="templates-grid">
                <div class="template-card card-hover">
                    <div class="template-icon">
                        <i class="bi bi-code-slash"></i>
                    </div>
                    <h3>Freelancer Web Development</h3>
                    <p class="template-desc">
                        Perfect for web developers and designers
                    </p>
                    <span class="template-tag">Invoice</span>
                    <div class="template-footer">
                        <i class="bi bi-stars"></i> Pre-filled with sample data
                    </div>
                </div>
                <div class="template-card card-hover">
                    <div class="template-icon">
                        <i class="bi bi-briefcase"></i>
                    </div>
                    <h3>Business Consulting</h3>
                    <p class="template-desc">
                        Ideal for management consultants and advisors
                    </p>
                    <span class="template-tag">Invoice</span>
                    <div class="template-footer">
                        <i class="bi bi-stars"></i> Pre-filled with sample data
                    </div>
                </div>
                <div class="template-card card-hover">
                    <div class="template-icon">
                        <i class="bi bi-bag"></i>
                    </div>
                    <h3>Product Sale Invoice</h3>
                    <p class="template-desc">
                        For retail and e-commerce businesses
                    </p>
                    <span class="template-tag">Invoice</span>
                    <div class="template-footer">
                        <i class="bi bi-stars"></i> Pre-filled with sample data
                    </div>
                </div>
                <div class="template-card card-hover">
                    <div class="template-icon">
                        <i class="bi bi-file-earmark-text"></i>
                    </div>
                    <h3>Quick Quote Template</h3>
                    <p class="template-desc">
                        Ready-to-use quote for quick estimates
                    </p>
                    <span class="template-tag">Quote</span>
                    <div class="template-footer">
                        <i class="bi bi-stars"></i> Pre-filled with sample data
                    </div>
                </div>
                <div class="template-card card-hover">
                    <div class="template-icon">
                        <i class="bi bi-tools"></i>
                    </div>
                    <h3>Service Provider</h3>
                    <p class="template-desc">
                        For service-based businesses
                    </p>
                    <span class="template-tag">Invoice</span>
                    <div class="template-footer">
                        <i class="bi bi-stars"></i> Pre-filled with sample data
                    </div>
                </div>
                <div class="template-card card-hover">
                    <div class="template-icon">
                        <i class="bi bi-cart"></i>
                    </div>
                    <h3>Standard Purchase Order</h3>
                    <p class="template-desc">
                        Order products from suppliers and vendors
                    </p>
                    <span class="template-tag">Purchase Order</span>
                    <div class="template-footer">
                        <i class="bi bi-stars"></i> Pre-filled with sample data
                    </div>
                </div>
                <div class="template-card card-hover">
                    <div class="template-icon">
                        <i class="bi bi-file-earmark-text"></i>
                    </div>
                    <h3>Credit Note / Refund</h3>
                    <p class="template-desc">
                        Issue refunds and handle returns or adjustments
                    </p>
                    <span class="template-tag">Credit Note</span>
                    <div class="template-footer">
                        <i class="bi bi-stars"></i> Pre-filled with sample data
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="value-section bg-main">
        <div class="container">
            <h2 class="value-title text-center">
                Stop Wasting Time on Invoicing
            </h2>
            <p class="value-subtitle text-center">
                Focus on what you do best while we handle the paperwork
            </p>

            <div class="row g-4 mt-4">

                <div class="col-md-6">
                    <div class="value-card card-hover">
                        <h5>Instant Access, Zero Friction</h5>
                        <p>
                            Skip the signup forms and verification emails.
                            Open the site and start invoicing immediately.
                            Your work is saved automatically, no account needed.
                        </p>
                    </div>
                </div>

                <div class="col-md-6">
                    <div class="value-card card-hover">
                        <h5>Your Data, Your Control</h5>
                        <p>
                            Unlike other tools, your invoices never leave your device.
                            Everything is stored locally in your browser, ensuring
                            maximum privacy and security.
                        </p>
                    </div>
                </div>

                <div class="col-md-6">
                    <div class="value-card card-hover">
                        <h5>Look Professional, Get Paid Faster</h5>
                        <p>
                            Clean, polished invoices that impress clients and speed
                            up payments. Professional formatting without the
                            professional price tag.
                        </p>
                    </div>
                </div>

                <div class="col-md-6">
                    <div class="value-card card-hover">
                        <h5>Free Forever, No Catch</h5>
                        <p>
                            No credit card, no trial period, no hidden fees.
                            Create unlimited invoices today, tomorrow, and forever.
                            It's that simple.
                        </p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <section class="faq-section bg-second">
        <div class="container">

            <h2 class="faq-title text-center">Common Questions</h2>
            <p class="faq-subtitle text-center">
                Quick answers to help you get started
            </p>

            <div class="faq-list">

                <div class="faq-card card-hover">
                    <h5>Is this really free with no limits?</h5>
                    <p>
                        Absolutely. Create as many invoices as you need, whenever you need them.
                        No subscription, no hidden costs, no expiration date.
                    </p>
                </div>

                <div class="faq-card card-hover">
                    <h5>What if I don't want to sign up?</h5>
                    <p>
                        Perfect! That's exactly how we designed it.
                        No registration required. Just visit the site,
                        create your invoice, and you're done.
                    </p>
                </div>

                <div class="faq-card card-hover">
                    <h5>How do you protect my information?</h5>
                    <p>
                        By not storing it at all. Your invoices and client data stay in your browser.
                        We never see it, store it, or have access to it.
                    </p>
                </div>

            </div>

            <p class="text-center mt-5 ">
                <NuxtLink to="#" class="q-para">See All Questions <i class="bi bi-arrow-right"></i></NuxtLink>
            </p>

        </div>
    </section>

    <section class="cta-section bg-main">
        <div class="cta-content">
            <h2 class="cta-title">Ready to Create Your First Invoice?</h2>

            <p class="cta-subtitle">
                Join thousands of freelancers and small businesses who trust EasyGoInvoice
                for their invoicing needs.
            </p>

            <button class="btn cta-btn btn-primary">Get Started Free</button>

            <div class="cta-note">
                No credit card required • No signup needed • Start in seconds
            </div>
        </div>
    </section>

    <footer class="footer">
        <div class="footer-container">
            <div class="footer-logo">
                EasyGoInvoice
            </div>

            <ul class="footer-links">
                <li>
                    <NuxtLink to="#">About Us</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="#">How It Works</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="#">FAQs</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="#">Privacy Policy</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="#">Terms</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="#">Support</NuxtLink>
                </li>
            </ul>
        </div>
        <div class="footer-divider"></div>
        <div class="copy">&copy 2026 EasyGoInvoice. All Rights Reserved.</div>
    </footer>

</template>

<style src="~/assets/css/index.css"></style>