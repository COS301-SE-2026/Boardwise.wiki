<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Boardwise Testing Document Policy</h1>
<p><em>Works On My Machine™</em></p>
<h2>Introduction</h2>
<p>Boardwise is a community-driven platform for boardgame enthusiasts to manage collections, join communities, organise events, access a shared rulebook library (with RAG-based Q&amp;A), and browse/trade through a peer-to-peer marketplace. This document sets out how testing is run on Boardwise; what gets tested, with what tools, under whose ownership, and what has to pass before it ships. The goal is a consistent process across the team: every feature is planned, tested, documented, and reviewed the same way, so the system stays aligned with the SRS and holds up as reliable, usable, and secure across collections, communities, events, the rulebook library (with RAG-based Q&amp;A), and the marketplace.</p>
<p>What follows covers our testing objectives, the testing types used at each layer (unit, integration, component, E2E), the tools and environments behind them, how defects get logged and closed out, the acceptance criteria a feature has to clear before merge, and who's responsible for what across the testing lifecycle.</p>
<h3>Testing Objectives</h3>
<ul>
<li>Verify that all functional requirements defined in the SRS are correctly implemented.</li>
<li>Ensure frontend-backend integration works as specified by each service's API contract.</li>
<li>Detect defects early, before merge into shared branches (<code>frontend-dev</code> &amp; <code>backend-dev</code>).</li>
<li>Validate data integrity across the MongoDB Atlas persistence layer.</li>
<li>Confirm JWT authentication is enforced correctly on protected endpoints.</li>
</ul>
<h2>Testing Types</h2>
<h3>Unit Testing</h3>
<p>Individual functions, methods, or components tested in isolation using the <strong>Arrange - Act - Assert</strong> pattern:</p>
<ul>
<li><strong>ARRANGE</strong>: Create the entities/inputs needed for the test</li>
<li><strong>ACT</strong>: Call the function/method/component under test</li>
<li><strong>ASSERT</strong>: Verify the expected outcome</li>
</ul>
<h4>Spring Boot Example: <code>ListingServiceTest</code> (JUnit 5 + Mockito)</h4>
<p>Testing <code>ListingService.createListing()</code> in isolation by mocking all dependencies (repositories, JWT service, S3 client) so no real database or storage calls are made.</p>
<ol>
<li><strong>Arrange:</strong>
<ol>
<li>Set up a fake user, a mock image file, and a listing request; stub the mocked repositories to return known values</li>
</ol>
</li>
<li><strong>Act:</strong>
<ol>
<li>Call <code>listingService.createListing()</code></li>
</ol>
</li>
<li><strong>Assert:</strong>
<ol>
<li>Check the returned listing has the correct title, price, condition, and genes</li>
<li>Confirm repository methods were called the expected number of times</li>
</ol>
</li>
</ol>
<pre><code class="language-java">@Test
void shouldCreateSaleListingWithBoardGameInRepo() {
    // ARRANGE
    when(jwtService.extractUserId(fakeToken)).thenReturn(new ObjectId());
    when(listingRepository.save(any(Listing.class))).thenReturn(fakeSavedListing);
    when(boardGameRepository.findByTitle("Ludo")).thenReturn(Optional.of(bg));

    // ACT
    ListingResponse res = listingService.createListing(listingRequest, fakeToken, mockImage);

    // ASSERT
    assertEquals("Ludo", res.gameTitle());
    assertEquals(250, res.price());
    verify(listingRepository, times(2)).save(any(Listing.class));
}
</code></pre>
<h4>Python Example: <code>text_extractor.py</code> (pytest + mock)</h4>
<p>Testing <code>extract_txt()</code>, which reads text from an uploaded rulebook PDF by attempting to extract the text using OCR as a fallback. External libraries (<code>fitz</code>, <code>pytesseract</code>) are mocked so no real PDF or OCR processing happens during the test.</p>
<ol>
<li><strong>Arrange:</strong>
<ol>
<li>Mock a PDF page and set what text it should "contain"</li>
</ol>
</li>
<li><strong>Act:</strong>
<ol>
<li>Call <code>extract_text()</code></li>
</ol>
</li>
<li><strong>Assert:</strong>
<ol>
<li>Check the correct text is returned and that OCR only runs when it's needed</li>
</ol>
</li>
</ol>
<pre><code class="language-python">@patch("app.services.extractor.fitz.open")
def test_extract_text_accepts_native_pdf_text(mock_fitz_open, safe_pdf_bytes):
    # ARRANGE
    mock_page = MagicMock()
    mock_page.get_text.return_value = "some long readable text..."
    mock_fitz_open.return_value.__enter__.return_value.__iter__.return_value = [mock_page]

    # ACT
    success, text = extract_text(safe_pdf_bytes)

    # ASSERT
    assert success is True
    mock_page.get_pixmap.assert_not_called()  # OCR was not needed
</code></pre>
<h4>Vitest Service Testing Example (Vitest + <code>@nuxt/test-utils</code>)</h4>
<pre><code class="language-javascript">import { describe, it, expect, vi, beforeEach } from 'vitest'
import { useCreateListing } from '~/composables/useCreateListing'

// Mock the module the composable depends on
vi.mock('~/services/listingApi', () =&gt; ({
  createListingRequest: vi.fn(),
}))

import { createListingRequest } from '~/services/listingApi'

describe('useCreateListing', () =&gt; {
  beforeEach(() =&gt; {
    vi.clearAllMocks()
  })

  it('should create a listing and return the mapped response', async () =&gt; {
    // ARRANGE
    const fakePayload = {
      gameTitle: 'Ludo',
      price: 250,
      condition: 'GOOD',
    }
    const fakeApiResponse = {
      id: 'abc123',
      gameTitle: 'Ludo',
      price: 250,
      condition: 'GOOD',
    }
    vi.mocked(createListingRequest).mockResolvedValue(fakeApiResponse)

    const { createListing } = useCreateListing()

    // ACT
    const result = await createListing(fakePayload)

    // ASSERT
    expect(result.gameTitle).toBe('Ludo')
    expect(result.price).toBe(250)
    expect(result.condition).toBe('GOOD')
    expect(createListingRequest).toHaveBeenCalledTimes(1)
    expect(createListingRequest).toHaveBeenCalledWith(fakePayload)
  })
})
</code></pre>
<h3>Integration Testing</h3>
<p>Integration tests cover:</p>
<ul>
<li><strong>Auth:</strong> JWT validation and role/ownership on protected endpoints</li>
<li><strong>Rulebook pipeline:</strong> upload to R2 storage → MongoDB metadata persistence layer → retrieval</li>
<li><strong>Board games and community listings:</strong> service → repository → MongoDB Atlas, verifying that the persisted document matches the request payload</li>
<li><strong>Event lifecycle:</strong> Event creation → Attendee/RSVP sync</li>
</ul>
<h3>Component Testing</h3>
<p>Vue 3 component behaviour tested in isolation using Vitest and Nuxt's test utilities (<code>@nuxt/test-utils</code>).</p>
<p><strong>Coverage areas:</strong></p>
<ul>
<li><strong>Props:</strong> correct rendering given various prop combinations</li>
<li><strong>Emits:</strong> correct events fired on user interaction (e.g. <code>@submit</code>, <code>@rsvp</code>)</li>
<li><strong>Rendering:</strong> conditional rendering, loading/error/empty states</li>
<li><strong>Composables:</strong> isolated logic tested independently of components where possible</li>
</ul>
<pre><code class="language-javascript">import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import RsvpButton from '~/components/events/RsvpButton.vue'

describe('RsvpButton', () =&gt; {
  it('renders "RSVP" when the user has not joined the event', () =&gt; {
    const wrapper = mount(RsvpButton, {
      props: { eventId: 'evt-1', isAttending: false, loading: false }
    })
    expect(wrapper.text()).toContain('RSVP')
    expect(wrapper.find('[data-test="spinner"]').exists()).toBe(false)
  })

  it('shows a loading state while the RSVP request is in flight', () =&gt; {
    const wrapper = mount(RsvpButton, {
      props: { eventId: 'evt-1', isAttending: false, loading: true }
    })
    expect(wrapper.find('[data-test="spinner"]').exists()).toBe(true)
  })

  it('emits @rsvp with the event id when clicked', async () =&gt; {
    const wrapper = mount(RsvpButton, {
      props: { eventId: 'evt-1', isAttending: false, loading: false }
    })
    await wrapper.find('button').trigger('click')
    expect(wrapper.emitted('rsvp')).toBeTruthy()
    expect(wrapper.emitted('rsvp')[0]).toEqual(['evt-1'])
  })
})
</code></pre>
<h3>End-to-End (E2E) Testing</h3>
<p>Example in Playwright:</p>
<pre><code class="language-javascript">test('Navigate From Landing page to Rulebooks and view a rulebook', async ({ page }) =&gt; {
  const targetPage = homepage;
  const sideBar = page.locator('nav.v-navigation-drawer--right');

  // land on page
  await page.goto(targetPage);

  // click first rulebook button
  const rulebooksBtn = page.getByRole('button', { name: 'Rulebooks' }).first(); // top rulebook button
  await rulebooksBtn.click();
  await expect(page).toHaveURL(/.*\/library/);
  await expect(page.getByRole('heading', { name: /library/i })).toBeVisible();

  // check to see if rulebook exists
  const rulebookCards = page.locator('.d-flex.overflow-x-auto');

  // wait for cards to actually show up
  await rulebookCards.waitFor({ state: 'visible' });

  // find all the listing cards
  const cards = rulebookCards.locator('.v-card');

  // VERY FRAGILE BANDILEEEEE!!!
  // wait to load
  await expect(cards.first()).toBeVisible({ timeout: 10000 }); // loading cards

  const firstRulebookCard = cards.first();
  const CardTitle = await firstRulebookCard.locator('.text-body-2').first().textContent();
  await firstRulebookCard.click();

  // check if sidebar opened
  await expect(sideBar).toBeVisible({ timeout: 5000 });
  await expect(sideBar).toHaveClass(/v-navigation-drawer--active/);

  const rulebookTitle = await sideBar.locator('h2').textContent();

  // check if loaded data matches for integrity purposes
  await expect(CardTitle.trim()).toMatch(rulebookTitle.trim());

  // GO TO RULEBOOK PAGE
  const readRulebookButton = page
    .locator('nav.v-navigation-drawer--right')
    .getByRole('button', { name: 'Read Rulebook' });
  await readRulebookButton.click();
  await expect(page).toHaveURL(/\/library\/read\/.+/);

  // ensure the right rulebook is seen
  const readingPageTitle = await page.locator('h1').textContent();
  await expect(readingPageTitle.trim()).toMatch(CardTitle.trim());
});
</code></pre>
<h2>Testing Tools &amp; Environments</h2>
<h3>Backend (Spring Boot / Java)</h3>

Tool | Purpose
-- | --
JUnit 5 | Test runner/framework: @Test, @BeforeEach, assertions (assertEquals, assertThat, assertThrows, assertNotThrows)
Mockito | Mocking framework for unit tests: @Mock, when(...).thenReturn(...), verify(...)
Spring Boot Test (@SpringBootTest) | Boots the full application for integration tests
MockMvc | Simulates HTTP requests against controllers without starting a real server
AssertJ | Assertion library often paired with JUnit for readability (assertThat(x).hasSize(1))


<h2>Acceptance Criteria</h2>
<ul>
<li>All acceptance criteria defined per user story are met.</li>
<li>No critical or high-severity defects remain open against the feature.</li>
<li>Code has been reviewed and approved by at least 2 other team members.</li>
<li>The feature has been merged into the appropriate dev branch with no unresolved merge conflicts.</li>
<li>Unit, Integration (for core features), and E2E tests exist and pass in CI.</li>
<li>Previously demoed features remain fully functional (regression check passed).</li>
</ul>
<h2>Roles &amp; Responsibilities</h2>
<ul>
<li>Each team member is responsible for testing the features/components they develop.</li>
<li>All code changes go through peer review before merging into shared branches.</li>
<li>At least 2 of the 5 team members must review and approve a change before a merge.</li>
<li>Single line/marginal changes that have no potential to break the system can be directly committed into the dev branch.</li>
<li>Only the team lead may PR into <code>main</code>.</li>
<li>The responsibility of testing is distributed amongst all developers, with peer review as the primary quality gate.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>