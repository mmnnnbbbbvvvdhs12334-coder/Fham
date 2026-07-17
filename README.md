export default {
  async fetch(request, env, ctx) {
    return new Response("Hello! Your Cloudflare Worker is working perfectly! 🎉", {
      headers: { "content-type": "text/plain; charset=utf-8" },
    });
  },
};
