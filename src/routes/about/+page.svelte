<script>
    let currentIndex = 0;
    
    const carouselItems = [
        {
            src: "https://de1wwae7728z6.cloudfront.net/images/about/0.jpg",
            alt: "headshot",
            description: "me!"
        },
        {
            src: "https://de1wwae7728z6.cloudfront.net/images/about/1.jpg",
            alt: "Oil paintings",
            description: "paintings"
        },
        {
            src: "https://de1wwae7728z6.cloudfront.net/images/about/2.jpg",
            alt: "Socks",
            description: "hand-knit socks"
        },
        {
            src: "https://de1wwae7728z6.cloudfront.net/images/about/3.jpg",
            alt: "Film Photography",
            description: "film photography"
        }
    ];
    
    function nextImage() {
        currentIndex = (currentIndex + 1) % carouselItems.length;
    }
    
    function prevImage() {
        currentIndex = (currentIndex - 1 + carouselItems.length) % carouselItems.length;
    }
</script>

<svelte:head>
    <title>About | Suanna Zhong</title>
</svelte:head>

<section>
    <h1>About</h1>
    <div class="about_columns">
        <div>
            <p>
                Hi there! I'm Suanna (pronounced Sue-Anne-Uh), an artist and creative 
                technologist based in San Francisco, CA. I used to do design in the 
                music industry and now I work as a software engineer. In May 2026, 
                I graduated from Carnegie Mellon University, earning a 
                Bachelors of Computer Science and Art. 
                <br /><br />
                I love working on 
                projects that reveal the unexpected ways these two disciplines 
                inform each other. That might look like building custom tools for artists,
                creating paintings that examine the labor behind computer programming,
                or doing ML research on how frontier models perform on creative tasks. 
                <br /><br />
                In my leisure time, I like knitting, cafe hopping, and going on 
                long walks in nature. 
                <br /><br />
                suannaz [at] alumni [dot] cmu [dot] edu
            </p>
            <h2>Selected Clients:</h2>
            <p>Adolescent Content, Akira Uchida, aron!, Basil Racuk, BonBonBardot!, Capitol Records, Charlie White, Chxrry, Clay, Common Sense Media, DAY6, Dehancer, Frankie Grande, Haiden Henderson, Hotels.com, Jeremy Zucker, Jillian Jacqueline, JYP Entertainment, Kali Uchis, Kid Cudi, Lang Lang, longq, Marcus Rahauser, Meta, Pinterest, Republic Records, Stray Kids, Virgin Music Group, VSCO, Webflow, & more</p>
        </div>
        <div class = "image-container">
            <div class = "carousel-wrapper">
                {#if carouselItems.length > 1}
                    <button class="carousel-btn prev-btn" on:click={prevImage} aria-label="Previous image">‹</button>
                {/if}
                <div class = "image-box">   
                    <img loading="eager" fetchpriority="high" decoding="async" src={carouselItems[currentIndex].src} alt={carouselItems[currentIndex].alt} />
                </div>
                {#if carouselItems.length > 1}
                    <button class="carousel-btn next-btn" on:click={nextImage} aria-label="Next image">›</button>
                {/if}
            </div>
            {#if carouselItems[currentIndex].description}
                <h3>
                    {carouselItems[currentIndex].description}
                </h3>
            {/if}
        </div>
    </div>
</section>

<style>
    .about_columns {
        display: grid;
        grid-template-columns: 1fr 1fr;
        column-gap: 30px;
    }

    .image-container {
        position: relative;
        max-width: 500px;
        aspect-ratio: 4 / 3;
        margin: 0 auto;
    }

    .carousel-wrapper {
        display: flex;
        align-items: center;
        gap: 10px;
        width: 100%;
        height: 100%;
    }

    .image-box {
        flex: 1;
        width: 100%;
        height: 100%;
        overflow: hidden;
    }

    .image-box img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
    }

    .carousel-btn {
        color: var(--color-code);
        border: none;
        width: 40px;
        height: 40px;
        border-radius: 50%;
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        transition: background 0.3s ease;
    }

    .carousel-btn:hover {
        color: var(--color-accent);
    }

    h3 {
        text-align: center;
        margin-top: 10px;
    }

    @media only screen and (max-width: 850px) {
        .about_columns {
            grid-template-columns: 1fr;
        }

        .image-container {
            width: 90%;
            aspect-ratio: 4 / 3;
            margin: 0 auto;
        }
    }

</style>
