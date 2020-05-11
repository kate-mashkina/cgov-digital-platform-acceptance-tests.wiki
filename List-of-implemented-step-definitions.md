Infographic

       ```gherkin
       Then language toggle is displayed with the href “href"
       Then language toggle is not displayed

        And there should be an infographic with the following
            | attribute | value   |

       Then there should be an infographic at position 1 with the following
            | attribute | value

        And "View and Print Infographic" link appears below caption text with the href “href” 
        And "View and Print Infographic" link should not appear
        And infographic at position 2 has a link "View and Print Infographic" with the href “href"

        And there should not be a "picture" tag
        And there should be a "picture" tag with the following sources
            | sourceSrc       | media    |     

```