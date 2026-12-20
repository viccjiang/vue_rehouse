<template>
  <section>
    <div class="card border-0 rounded-0 bg-dark text-white mb-5">
      <div
        class="filters"
        style="
          height: 200px;
          background-image: url(https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2022vue3/1648375826670.jpg);
          background-size: cover;
          background-position: center center;
          background-attachment: fixed;
        "
      />
      <div
        class="
          card-img-overlay
          d-flex
          flex-column
          justify-content-center
          align-item-center
        "
      >
        <h1 class="card-title text-center fw-bold">
          關於 <span class="brandlogos">re.</span
          ><span class="brandlogo">HOUSE </span>
        </h1>
      </div>
    </div>
    <div class="about container">
      <div class="contentText text-center my-5">
        <p>
          <br />

          成立於 2021 年，疫情打亂生活，<br />
          <br />
          決定開始長期的居家辦公生活，<br />
          <br />
          有了一個屬於自己的空間後，<br />
          <br />
          發現挑選傢俱、搭配風格是多麽療癒的事情，<br />
          <br />
          於是開始經營起自己的居家風格！<br />
          <br />
          也希望把這種經驗分享給，<br />
          <br />
          喜歡打造生活風格的你。<br />
          <br />
        </p>

        <blockquote class="mb-5 blockquote">
          <p><mark> 我們將帶你進入美好生活，讓你享受每一刻精彩！ </mark></p>
          <p><mark>一起為您打造美好居家生活 ，Make Life Easier！</mark></p>
        </blockquote>

        <ul class="row g-0 list-unstyled flex-md-nowrap">
          <li
            class="
              reservation__item
              text-white
              col-md-4
              bg-cover
              darker
              me-0 me-md-1
              mb-1 mb-md-0
            "
            style="
              background-image: url('https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2022vue3/1648448385536.jpg');
            "
          >
          <RouterLink to="/products" class="text-white">
            <div
                class="
                  card-img-overlay
                  d-flex
                  align-items-center
                  justify-content-center
                  h-100
                "
              >
                <h4 class="card-title font-weight-bold">舒適環境</h4>
              </div>
          </RouterLink>
          </li>
          <li
            class="
              reservation__item
              bg-cover
              text-white
              col-md-3
              darker
              me-0 me-md-1
              mb-1 mb-md-0
            "
            style="
              background-image: url('https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2022vue3/1648450996072.jpg');
            "
          >
          <RouterLink to="/products" class="text-white">
              <div
                class="
                  card-img-overlay
                  d-flex
                  align-items-center
                  justify-content-center
                "
              >
                <h4 class="card-title font-weight-bold">居家必備</h4>
              </div>
          </RouterLink>
          </li>
          <li
            class="
              d-flex
              flex-column
              justify-content-between
              col-md-3
              me-0 me-md-1
              mb-1 mb-md-0
            "
          >
            <div
              class="
                reservation__item
                card
                text-white
                bg-cover
                darker
                mb-1
                rounded-0
              "
              style="
                background-image: url('https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2022vue3/1648451331482.jpg');
              "
            >
            <RouterLink to="/products" class="text-white">
                <div
                  class="
                    card-img-overlay
                    d-flex
                    align-items-center
                    justify-content-center
                  "
                >
                  <h4 class="card-title font-weight-bold">極緻收納</h4>
                </div>
            </RouterLink>
            </div>
            <div
              class="
                reservation__item
                card
                text-white
                bg-cover
                darker
                rounded-0
              "
              style="
                background-image: url('https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2022vue3/1648451466363.jpg');
              "
            >
            <RouterLink to="/products" class="text-white">
                <div
                  class="
                    reservation__item
                    card-img-overlay
                    d-flex
                    align-items-center
                    justify-content-center
                  "
                >
                  <h4 class="card-title font-weight-bold">空間專家</h4>
                </div>
              </RouterLink>
            </div>
          </li>
          <li
            class="
              reservation__item
              card
              text-white
              col-md-2
              bg-cover
              darker
              rounded-0
            "
            style="
              background-image: url('https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2022vue3/1648448430217.jpg');
            "
          >
            <RouterLink to="/products" class="text-white">
              <div
                class="
                  card-img-overlay
                  d-flex
                  align-items-center
                  justify-content-center
                "
              >
                <h4 class="card-title font-weight-bold">美好生活</h4>
              </div>
            </RouterLink>
          </li>
        </ul>
        <RouterLink to="/products">
          <button
            type="button"
            class="btn btn-outline-soft rounded-pill mt-4 py-3 px-5"
          >
            屬於你的美好生活指南
          </button>
        </RouterLink>
      </div>
    </div>
  </section>
</template>

<style lang="scss">
  ul,
  ol {
    list-style: none;
    padding: 0;
  }
  .filters {
    filter: brightness(0.8);
  }
  .bg-cover {
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
  }
  .darker {
    filter: brightness(0.8);
  }
  .reservation__item {
    min-height: 132px;
    filter: brightness(0.8);
  }
  .reservation__item:hover {
    min-height: 132px;
    filter: brightness(1);
  }
</style>
