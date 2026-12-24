
/* CHRISTMAS WEBSITE NAVIGATION */

window.goToPage = function(number) {

  const pages = document.querySelectorAll(".page");

  pages.forEach(function(page) {
    page.classList.remove("active");
  });

  const target = document.getElementById("page" + number);

  if (target) {
    target.classList.add("active");
    window.scrollTo(0, 0);
  }

};


/* SNOWFALL */

const snow = document.getElementById("snow");

if (snow) {
  for (let i = 0; i < 60; i++) {
    const flake = document.createElement("span");
    flake.className = "flake";
    flake.textContent = "❄";
    flake.style.left = Math.random() * 100 + "%";
    flake.style.animationDuration = (Math.random() * 8 + 5) + "s";
    flake.style.animationDelay = Math.random() * 5 + "s";
    snow.appendChild(flake);
  }
}


/* MUSIC */

const music = document.getElementById("music");
const musicBtn = document.getElementById("musicBtn");

if (music && musicBtn) {
  musicBtn.addEventListener("click", async function() {
    if (music.paused) {
      try {
        await music.play();
        musicBtn.textContent = "♫ Music: ON";
      } catch (e) {
        musicBtn.textContent = "♫ Music unavailable";
      }
    } else {
      music.pause();
      musicBtn.textContent = "♫ Music: OFF";
    }
  });
}


/* GIFT OPENING */

const giftBox = document.getElementById("giftBox");
const hiddenMessage = document.getElementById("hiddenMessage");
const clickText = document.getElementById("clickText");

if (giftBox && hiddenMessage && clickText) {

  giftBox.addEventListener("click", function() {

    if (giftBox.classList.contains("open")) return;

    giftBox.classList.add("open");

    clickText.style.display = "none";

    setTimeout(function() {
      hiddenMessage.classList.add("show");
    }, 800);

  });

}

/* PASSWORD PROTECTION */

const correctPassword = "0125";

const passwordForm =
  document.getElementById("passwordForm");

const passwordInput =
  document.getElementById("passwordInput");

const passwordScreen =
  document.getElementById("passwordScreen");

const passwordError =
  document.getElementById("passwordError");

passwordForm.addEventListener("submit", function(event) {

  event.preventDefault();

  if (passwordInput.value === correctPassword) {

    passwordScreen.style.display = "none";

    passwordError.style.display = "none";

  } else {

    passwordError.style.display = "block";

    passwordInput.value = "";

    passwordInput.focus();

  }

});

